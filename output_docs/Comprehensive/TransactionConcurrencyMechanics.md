# Transaction & Concurrency Mechanics

This document dissects Realm's transaction system and concurrency model, covering write transaction lifecycle, read/write isolation levels, actor/queue usage for background persistence, and the notification system (KVO/AsyncStream).

## 1. Write Transaction Lifecycle

### Transaction State Machine
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> ActiveWrite : beginWriteTransaction()
    ActiveWrite --> Committing : commitWriteTransaction()
    ActiveWrite --> RollingBack : cancelWriteTransaction()
    Committing --> Idle : Success
    Committing --> RollingBack : Failure
    RollingBack --> Idle
    Idle --> [*] : Realm Closed
    
    note right of ActiveWrite
        Modifications allowed
        Objects can be created/updated/deleted
        Changes visible only within transaction
    end note
    
    note right of Committing
        Atomic persistence
        Version advancement
        Notification delivery
    end note
```

### Transaction States
1. **Idle**: No active transaction. Realm is in read-only mode.
2. **Active Write Transaction**: After `beginWriteTransaction()` is called.
3. **Committing**: During `commitWriteTransaction()` execution.
4. **Rolling Back**: During `cancelWriteTransaction()` execution.

### Core Implementation

The transaction lifecycle is managed in `RLMRealm.mm`:

```objc
- (BOOL)beginWriteTransactionWithError:(NSError **)error {
    try {
        _realm->begin_transaction();
        return YES;
    }
    catch (...) {
        RLMRealmTranslateException(error);
        return NO;
    }
}

- (BOOL)commitWriteTransactionWithoutNotifying:(NSArray<RLMNotificationToken *> *)tokens error:(NSError **)error {
    for (RLMNotificationToken *token in tokens) {
        [token suppressNextNotification];
    }

    try {
        _realm->commit_transaction();
        return YES;
    }
    catch (...) {
        RLMRealmTranslateException(error);
        return NO;
    }
}

- (void)cancelWriteTransaction {
    try {
        _realm->cancel_transaction();
    }
    catch (std::exception &ex) {
        @throw RLMException(ex);
    }
}
```

### Transaction Block API
Realm provides convenience APIs for transaction blocks that handle begin/commit/rollback automatically:

```objc
- (BOOL)transactionWithoutNotifying:(NSArray<RLMNotificationToken *> *)tokens 
                              block:(__attribute__((noescape)) void(^)(void))block 
                              error:(NSError **)error {
    [self beginWriteTransactionWithError:error];
    block();
    if (_realm->is_in_transaction()) {
        return [self commitWriteTransactionWithoutNotifying:tokens error:error];
    }
    return YES;
}
```

**Key Behavior**: If the block throws an exception or returns early without committing, the transaction is automatically rolled back.

### Thread Safety Enforcement
Each Realm instance is confined to its creation thread (or dispatch queue). The `verifyThread` method validates this:

```objc
- (void)verifyThread {
    try {
        _realm->verify_thread();
    }
    catch (std::exception const& e) {
        @throw RLMException(e);
    }
}
```

## 2. Read/Write Isolation Levels

### MVCC (Multi-Version Concurrency Control)
```mermaid
timeline
    title Realm MVCC Timeline
    section Version 1
        Reader A : Pins v1
        Writer X : Begins write<br>based on v1
    section Version 2
        Reader B : Pins v2
        Writer X : Commits → v2
        Reader A : Still sees v1
    section Version 3
        Writer Y : Begins write<br>based on v2
        Reader A : Refreshes → v2
        Reader B : Still sees v2
    section Version 4
        Writer Y : Commits → v3
        Reader C : Pins v3
```

Realm uses MVCC to provide snapshot isolation:

- **Readers never block writers, writers never block readers**
- Each transaction operates on a consistent snapshot of the database
- Write transactions create new versions; readers continue accessing old versions
- Automatic version management via Realm Core's `SharedGroup`

### Isolation Architecture
```mermaid
graph TB
    subgraph "Realm Core"
        SG[SharedGroup]
        V1[Version 1]
        V2[Version 2]
        V3[Version 3]
        
        SG --> V1
        SG --> V2
        SG --> V3
    end
    
    subgraph "Reader Threads"
        R1[Reader A<br>Pinned to v1]
        R2[Reader B<br>Pinned to v2]
        R3[Reader C<br>Pinned to v3]
        
        R1 --> V1
        R2 --> V2
        R3 --> V3
    end
    
    subgraph "Writer Threads"
        W1[Writer X<br>Creating v2]
        W2[Writer Y<br>Creating v3]
        
        W1 --> V2
        W2 --> V3
    end
    
    V1 -->|read| R1
    V2 -->|read| R2
    V3 -->|read| R3
```

### Isolation Guarantees

1. **Read Committed**: Readers see committed changes from other transactions after refresh
2. **Repeatable Read**: Within a single read transaction, results remain consistent
3. **Snapshot Isolation**: Write transactions operate on isolated snapshots

### Implementation Details

The isolation is implemented in Realm Core's transaction layer:
- `SharedGroup::begin_read()` pins a specific version
- `SharedGroup::begin_write()` creates a new version based on the latest
- `SharedGroup::commit()` atomically advances the version

### Concurrent Write Handling
Multiple threads can attempt writes concurrently, but only one succeeds:

1. **Optimistic Concurrency Control**: Write transactions proceed optimistically
2. **Version Validation**: On commit, the transaction validates no conflicting writes occurred
3. **Automatic Retry**: Higher-level APIs can retry on conflict (not automatic in base API)

## 3. Actor/Queue Usage for Background Persistence

### Scheduler Architecture
```mermaid
graph TB
    subgraph "Confinement Types"
        MAIN[Main RunLoop Scheduler]
        QUEUE[Dispatch Queue Scheduler]
        ACTOR[Actor Scheduler]
        THREAD[Thread Scheduler]
        
        MAIN -->|CFRunLoop| MAIN_RL[Main RunLoop]
        QUEUE -->|GCD| DISPATCH[Dispatch Queue]
        ACTOR -->|Swift| SWIFT_ACTOR[Swift Actor]
        THREAD -->|pthread| PTHREAD[POSIX Thread]
    end
    
    subgraph "Realm Instances"
        R1[Realm A<br>Main Thread]
        R2[Realm B<br>Background Queue]
        R3[Realm C<br>Actor-Isolated]
        
        R1 --> MAIN
        R2 --> QUEUE
        R3 --> ACTOR
    end
    
    subgraph "Operations"
        WRITE[Write Transactions]
        READ[Read Operations]
        NOTIF[Notifications]
        
        WRITE --> R1
        WRITE --> R2
        READ --> R3
        NOTIF --> MAIN
    end
    
    MAIN_RL -->|Serialized| R1
    DISPATCH -->|Serialized| R2
    SWIFT_ACTOR -->|Actor-isolated| R3
```

### Scheduler-Based Confinement
Realm 10+ introduces `RLMScheduler` for flexible thread/queue confinement:

```objc
@interface RLMScheduler : NSObject
@property (class, readonly) RLMScheduler *mainRunLoop;
@property (class, readonly) RLMScheduler *currentRunLoop;
- (instancetype)initWithQueue:(dispatch_queue_t)queue;
- (void)invoke:(dispatch_block_t)block;
@end
```

### Async Write Operations
Background persistence uses async transactions:

```objc
- (RLMAsyncTransactionId)beginAsyncWriteTransaction:(void(^)())block {
    try {
        return _realm->async_begin_transaction(block);
    }
    catch (std::exception &ex) {
        @throw RLMException(ex);
    }
}

- (RLMAsyncTransactionId)commitAsyncWriteTransaction {
    try {
        return _realm->async_commit_transaction();
    }
    catch (...) {
        RLMRealmTranslateException(nil);
        return 0;
    }
}
```

### AsyncOpen Task Pattern
For background Realm opening with proper confinement:

```objc
@implementation RLMAsyncOpenTask {
    RLMRealmConfiguration *_configuration;
    RLMScheduler *_scheduler;
    RLMRealm *_backgroundRealm;
}

- (void)startAsyncOpen {
    // Open in background queue
    _backgroundRealm = [RLMRealm realmWithConfiguration:_configuration
                                             confinedTo:RLMScheduler.currentRunLoop 
                                                 error:&error];
    
    // Switch to target scheduler for finalization
    [_scheduler invoke:^{
        [self openFinalRealmAndCallCompletion];
    }];
}
```

### Actor Support
Swift Actor integration is provided through custom schedulers:

```objc
@interface RLMActorScheduler : RLMScheduler
- (instancetype)initWithActor:(id)actor;
@end
```

The actor scheduler ensures Realm access is serialized within the actor's isolated context.

## 4. Notification System

### Notification Architecture
```mermaid
flowchart TD
    subgraph "Write Transaction"
        WT[Write Transaction Commit]
        CS[Collection ChangeSet]
        OS[Object State Changes]
        
        WT --> CS
        WT --> OS
    end
    
    subgraph "Binding Context"
        BC[RLMNotificationHelper]
        WC[will_change/did_change]
        RN[Realm Notifications]
        
        CS --> BC
        OS --> BC
        BC --> WC
        BC --> RN
    end
    
    subgraph "Delivery Layer"
        KVO[KVO Delivery]
        ASYNC[AsyncStream/Combine]
        BLOCK[Notification Blocks]
        
        WC --> KVO
        RN --> ASYNC
        RN --> BLOCK
    end
    
    subgraph "Consumers"
        UI[UI Components]
        ACT[Swift Actors]
        BG[Background Queues]
        
        KVO --> UI
        ASYNC --> ACT
        BLOCK --> BG
    end
```

### KVO (Key-Value Observing)
Realm provides automatic KVO for managed objects:

#### Observation Infrastructure
`RLMObservation.mm` implements KVO support:

```objc
class RLMObservationInfo {
    RLMClassInfo *objectSchema;
    realm::Obj row;
    id object;
    std::vector<RLMObservedKeyPath> observedKeyPaths;
};
```

#### KVO Integration Points
1. **Managed Object Setters**: Call `willChange`/`didChange` automatically
2. **Collection Modifications**: Notify through `NSKeyValueChange` indices
3. **Link Changes**: Cascade notifications through object graphs

#### SwiftUI Integration
Special handling for SwiftUI's observation:

```objc
BOOL requiresSwiftUIObservers = [RLMSwiftUIKVO removeObserversFromObject:objBase];
if (!requiresSwiftUIObservers) {
    @throw RLMException(@"Cannot add an object with observers to a Realm");
}
```

### Change Notifications (AsyncStream/Combine)

#### Realm-Level Notifications
```objc
- (RLMNotificationToken *)addNotificationBlock:(RLMNotificationBlock)block {
    [self verifyNotificationsAreSupported:false];
    
    RLMRealmNotificationToken *token = [[RLMRealmNotificationToken alloc] init];
    token.realm = self;
    token.block = block;
    [_notificationHandlers addObject:token];
    return token;
}
```

#### Collection Notifications
Results, List, Set, and Dictionary support fine-grained change notifications:

```objc
- (realm::NotificationToken)addNotificationCallback:(id)block
keyPaths:(std::optional<std::vector<std::vector<std::pair<realm::TableKey, realm::ColKey>>>>&&)keyPaths {
    return _backingCollection.add_notification_callback([=](realm::CollectionChangeSet const& changes) {
        // Convert to ObjC/Swift and invoke block
    });
}
```

#### Swift AsyncStream Integration
Combine publishers are bridged to AsyncStream in Swift:

```swift
extension Results {
    @available(macOS 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0, *)
    public var publisher: RealmPublishers.Value<Results> {
        RealmPublishers.Value(self)
    }
    
    @available(macOS 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0, *)
    public func changesetPublisher() -> RealmPublishers.Changeset<Results> {
        RealmPublishers.Changeset(self)
    }
}
```

### Notification Delivery Guarantees

1. **Coalescing**: Multiple changes within a single transaction produce one notification
2. **Ordering**: Notifications are delivered in commit order
3. **Thread Confinement**: Notifications delivered on creating thread/queue
4. **Skip Support**: `commitWriteTransactionWithoutNotifying:` allows suppressing specific tokens

## 5. Concurrent Write Testing

### Concurrent Write Architecture
```mermaid
sequenceDiagram
    participant MT as Main Thread
    participant T1 as Thread 1
    participant T2 as Thread 2
    participant T3 as Thread 3
    participant T4 as Thread 4
    participant SG as SharedGroup
    participant FS as File System
    
    MT->>SG: Create Realm (v1)
    MT->>SG: Write initial object
    MT->>SG: Commit → v2
    
    par Thread 1
        T1->>SG: Open Realm at v2
        T1->>SG: Begin write (v2)
        T1->>SG: Create objects
        T1->>SG: Commit → v3
        T1->>FS: Persist changes
    and Thread 2
        T2->>SG: Open Realm at v2
        T2->>SG: Begin write (v2)
        T2->>SG: Create objects
        T2->>SG: Commit → v4 (conflict!)
        T2->>SG: Retry with v3
        T2->>SG: Commit → v5
        T2->>FS: Persist changes
    and Thread 3
        T3->>SG: Open Realm at v2
        T3->>SG: Read objects (v2)
        T3->>SG: Refresh to v5
        T3->>SG: Read objects (v5)
    and Thread 4
        T4->>SG: Open Realm at v5
        T4->>SG: Begin write (v5)
        T4->>SG: Create objects
        T4->>SG: Commit → v6
        T4->>FS: Persist changes
    end
    
    MT->>SG: Refresh to v6
    MT->>SG: Verify all objects
```

### XCTest Snippet for Concurrent Writes

```objc
@interface ConcurrentWriteTests : RLMTestCase
@end

@implementation ConcurrentWriteTests

- (void)testConcurrentWritesFromMultipleThreads {
    RLMRealm *realm = [self realmWithTestPath];
    
    // Create initial object
    [realm transactionWithBlock:^{
        [IntObject createInRealm:realm withValue:@[@0]];
    }];
    
    const int threadCount = 4;
    const int writesPerThread = 100;
    dispatch_group_t group = dispatch_group_create();
    
    for (int i = 0; i < threadCount; i++) {
        dispatch_group_enter(group);
        dispatch_async(dispatch_get_global_queue(QOS_CLASS_USER_INITIATED, 0), ^{
            @autoreleasepool {
                // Each thread gets its own Realm instance
                RLMRealm *threadRealm = [RLMRealm realmWithURL:realm.configuration.fileURL];
                
                for (int j = 0; j < writesPerThread; j++) {
                    NSError *error;
                    BOOL success = [threadRealm transactionWithBlock:^{
                        IntObject *obj = [IntObject createInRealm:threadRealm withValue:@[@(i * writesPerThread + j)]];
                        obj.intCol = i * writesPerThread + j;
                    } error:&error];
                    
                    if (!success) {
                        // Handle conflict - retry or log
                        NSLog(@"Write failed: %@", error);
                    }
                }
            }
            dispatch_group_leave(group);
        });
    }
    
    // Wait for all threads
    dispatch_group_wait(group, DISPATCH_TIME_FOREVER);
    
    // Verify total count
    [realm refresh];
    XCTAssertEqual([IntObject allObjectsInRealm:realm].count,
                   threadCount * writesPerThread + 1); // +1 for initial object
}

- (void)testWriteTransactionIsolation {
    RLMRealm *readerRealm = [self realmWithTestPath];
    RLMRealm *writerRealm = [RLMRealm realmWithURL:readerRealm.configuration.fileURL];
    
    // Reader sees initial state
    XCTAssertEqual([IntObject allObjectsInRealm:readerRealm].count, 0);
    
    // Writer makes changes
    [writerRealm transactionWithBlock:^{
        [IntObject createInRealm:writerRealm withValue:@[@1]];
    }];
    
    // Reader doesn't see changes until refresh
    XCTAssertEqual([IntObject allObjectsInRealm:readerRealm].count, 0);
    
    [readerRealm refresh];
    XCTAssertEqual([IntObject allObjectsInRealm:readerRealm].count, 1);
}

- (void)testNotificationDeliveryDuringConcurrentWrites {
    RLMRealm *realm = [self realmWithTestPath];
    
    __block int notificationCount = 0;
    XCTestExpectation *expectation = [self expectationWithDescription:@"Notifications delivered"];
    expectation.expectedFulfillmentCount = 10;
    
    RLMNotificationToken *token = [realm addNotificationBlock:^(RLMNotification notification, RLMRealm *realm) {
        notificationCount++;
        [expectation fulfill];
    }];
    
    // Concurrent writers
    dispatch_queue_t queue = dispatch_queue_create("test.queue", DISPATCH_QUEUE_CONCURRENT);
    for (int i = 0; i < 10; i++) {
        dispatch_async(queue, ^{
            @autoreleasepool {
                RLMRealm *writer = [RLMRealm realmWithURL:realm.configuration.fileURL];
                [writer transactionWithBlock:^{
                    [IntObject createInRealm:writer withValue:@[@(i)]];
                }];
            }
        });
    }
    
    [self waitForExpectationsWithTimeout:5.0 handler:nil];
    [token invalidate];
    
    // Notifications may be coalesced, but at least one should fire
    XCTAssertGreaterThan(notificationCount, 0);
}

@end
```

## 6. Comparison to Realm's Thread Confinement

### Traditional Thread Confinement (Pre-Scheduler)
- **Strict thread affinity**: Realm instances bound to creation thread
- **Manual thread-safe references**: `RLMThreadSafeReference` required for cross-thread passing
- **Verification overhead**: `verifyThread` called on most operations

### Modern Scheduler-Based Confinement
- **Flexible confinement**: Can bind to threads, dispatch queues, or actors
- **Automatic scheduling**: `RLMScheduler` handles execution context switching
- **Reduced boilerplate**: Less manual thread-safe reference usage

### Thread-Safe Reference Implementation
```objc
@implementation RLMThreadSafeReference {
    realm::ThreadSafeReference _reference;
    id _metadata;
    Class _type;
}

- (instancetype)initWithThreadConfined:(id<RLMThreadConfined>)threadConfined {
    _reference = [(id<RLMThreadConfined_Private>)threadConfined makeThreadSafeReference];
    _metadata = ((id<RLMThreadConfined_Private>)threadConfined).objectiveCMetadata;
    _type = threadConfined.class;
}
```

### Performance Implications
- **Thread confinement**: Fast intra-thread access, expensive cross-thread
- **MVCC overhead**: Version management adds memory overhead for long-lived read transactions
- **Notification scaling**: Large numbers of observed objects impact write performance

## 7. Best Practices & Pitfalls

### Transaction Guidelines
1. **Keep transactions short**: Minimize duration to reduce conflict probability
2. **Batch modifications**: Group related changes in single transactions
3. **Handle conflicts**: Implement retry logic for contentious writes
4. **Use async writes**: For background operations, prefer async transaction APIs

### Concurrency Patterns
1. **One Realm per thread/queue**: Never share Realm instances across threads
2. **Refresh strategically**: Call `refresh` before reading recent changes
3. **Monitor notification backlog**: Too many pending notifications can cause memory pressure
4. **Freeze for cross-thread sharing**: Use `freeze()` for safe immutable snapshots

### Common Issues
1. **Notification deadlocks**: Avoid beginning write transactions in notification handlers
2. **Thread verification failures**: Ensure Realm access stays on creation thread
3. **Version pinning**: Long-lived read transactions prevent storage reclamation
4. **Actor reentrancy**: Be careful with async/await in actor-isolated Realms

## 8. Implementation Notes

### Core Dependencies
- **Realm Core MVCC**: Provides foundational versioning and isolation
- **Object Store**: Implements cross-platform transaction coordination
- **Grand Central Dispatch**: Used for async operations and scheduler integration

### Platform-Specific Considerations
- **iOS/macOS**: Run loop integration for automatic refresh
- **Swift Concurrency**: Actor support requires macOS 12+/iOS 15+
- **WatchOS**: Reduced memory footprint affects transaction size limits

### Testing Strategy
The test suite validates:
- Transaction atomicity and rollback
- Concurrent write isolation
- Notification delivery guarantees
- Thread confinement enforcement
- Scheduler-based execution

See `Realm/Tests/TransactionTests.m`, `Realm/Tests/AsyncTests.m`, and `RealmSwift/Tests/ConcurrencyTests.swift` for comprehensive test coverage.