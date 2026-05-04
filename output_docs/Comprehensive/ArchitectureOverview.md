# Architecture Overview

> **Framework:** Realm Swift Community (v20.0.4)  
> **Core Engine:** Realm Core v20.1.4 (C++)  
> **Language:** Swift 5.10 / Swift 6 · Objective-C++ bridge · C++20 core  
> **Platforms:** iOS 12+, macOS 10.13+, tvOS 12+, watchOS 4+

---

## 1. Directory Layout Summary

```
realm-swift-community/
├── Package.swift                         # SPM manifest; declares Realm & RealmSwift targets
├── Realm/                                # 🔷 Objective-C++ SDK (bridge layer)
│   ├── Realm.h                           # Umbrella header — imports all public RLM* headers
│   ├── RLMRealm.h / .mm                 # Core Realm manager (open, config, transactions)
│   ├── RLMRealmConfiguration.h / .mm    # Configuration struct (file URL, encryption, schema)
│   ├── RLMObject.h / .mm               # Object base class (managed model instances)
│   ├── RLMObjectBase.h / .mm           # Root base for all Realm objects
│   ├── RLMObjectSchema.h / .mm         # Runtime schema descriptor per object type
│   ├── RLMProperty.h / .mm             # Property descriptor (type, optional, indexed, accessor)
│   ├── RLMSchema.h / .mm               # Collection of all object schemas in a Realm
│   ├── RLMResults.h / .mm              # Lazy query result container
│   ├── RLMArray.h / .mm                # To-many relationship (ordered)
│   ├── RLMSet.h / .mm                  # To-many relationship (unordered, unique)
│   ├── RLMDictionary.h / .mm           # Key-value collection (Map backing)
│   ├── RLMManagedArray.mm              # Managed (live) array implementation
│   ├── RLMManagedSet.mm                # Managed (live) set implementation
│   ├── RLMManagedDictionary.mm         # Managed (live) dictionary implementation
│   ├── RLMMigration.h / .mm           # Schema migration engine
│   ├── RLMQueryUtil.hpp / .mm         # NSPredicate → core query translation
│   ├── RLMPredicateUtil.hpp / .mm     # Predicate utility helpers
│   ├── RLMObjectStore.h / .mm         # Low-level object CRUD operations
│   ├── RLMObservation.hpp / .mm       # KVO / change notification plumbing
│   ├── RLMSectionedResults.h / .mm    # Sectioned query results
│   ├── RLMGeospatial.h / .mm          # Geospatial query types
│   ├── RLMValue.h / .mm               # Mixed/Any type support
│   ├── RLMScheduler.h / .mm           # Thread/run-loop scheduler abstraction
│   ├── RLMAccessor.h / .mm            # Dynamic accessor injection (KVO-compliant)
│   ├── RLMClassInfo.hpp / .mm         # Schema ↔ core table mapping
│   ├── RLMUtil.hpp / .mm              # Misc utilities
│   ├── RLMError.h / .mm              # Error domain & codes
│   ├── RLMLogger.h / .mm             # Logging subsystem
│   ├── RLMThreadSafeReference.h / .mm # Cross-thread object transport
│   ├── Swift/
│   │   └── RLMSupport.swift            # Swift extensions for RLM* ObjC types
│   ├── Tests/                           # ObjC & Swift tests for RLM layer
│   └── TestUtils/                       # Test utility classes
│
├── RealmSwift/                          # 🟢 Pure Swift SDK (public API surface)
│   ├── Realm.swift                      # ⭐ Realm struct — main entry point
│   ├── RealmConfiguration.swift         # ⭐ Configuration struct (Swift-native)
│   ├── Object.swift                     # ⭐ Object class — model base
│   ├── EmbeddedObject.swift            # ⭐ EmbeddedObject (owned, non-top-level)
│   ├── PersistedProperty.swift          # ⭐ @Persisted property wrapper
│   ├── Results.swift                    # ⭐ Results<Element> — query results
│   ├── Query.swift                      # ⭐ Type-safe query builder (KeyPath-based)
│   ├── List.swift                       # ⭐ List<Element> — ordered to-many
│   ├── Map.swift                        # ⭐ Map<Key, Value> — key-value store
│   ├── MutableSet.swift                # ⭐ MutableSet<Element> — unordered to-many
│   ├── LinkingObjects.swift            # ⭐ Backlink resolution
│   ├── Schema.swift                     # Schema introspection
│   ├── ObjectSchema.swift              # Object schema descriptor
│   ├── Property.swift                   # Property descriptor
│   ├── Migration.swift                  # Migration API
│   ├── SortDescriptor.swift            # Sort descriptors
│   ├── SectionedResults.swift          # Sectioned results
│   ├── SwiftUI.swift                    # SwiftUI property wrappers (@ObservedResults, etc.)
│   ├── Combine.swift                    # Combine publishers (valuePublisher, changesetPublisher)
│   ├── Projection.swift                # Projection pattern (view models from objects)
│   ├── ThreadSafeReference.swift       # Cross-thread references + @ThreadSafe wrapper
│   ├── RealmCollection.swift           # RealmCollection protocol + default implementations
│   ├── RealmKeyedCollection.swift      # RealmKeyedCollection protocol
│   ├── RealmProperty.swift             # Legacy property wrapper
│   ├── Optional.swift                   # RealmOptional (legacy)
│   ├── Aliases.swift                    # Type aliases
│   ├── AnyRealmValue.swift             # Mixed/Any type wrapper
│   ├── CustomPersistable.swift         # Custom persistable type support
│   ├── Decimal128.swift                # Decimal128 type
│   ├── ObjectId.swift                  # ObjectId type
│   ├── Geospatial.swift                # Geospatial types (GeoBox, GeoPolygon, GeoCircle)
│   ├── Error.swift                      # Swift error types
│   ├── Util.swift                       # Utility functions
│   ├── ObjectiveCSupport.swift         # ObjC interop helpers
│   │
│   ├── Impl/                            # 🔒 Internal implementation details
│   │   ├── Persistable.swift            # _Persistable protocol — get/set property on objects
│   │   ├── BasicTypes.swift             # Primitive type conformances (Int, String, Date…)
│   │   ├── ComplexTypes.swift           # Complex type conformances (Object, List, Map, Optional…)
│   │   ├── ObjcBridgeable.swift         # Swift ↔ ObjC value bridging (_ObjcBridgeable)
│   │   ├── SchemaDiscovery.swift        # Runtime schema introspection via Mirror
│   │   ├── CollectionAccess.swift       # Collection accessor helpers
│   │   ├── PropertyAccessors.swift      # PersistedPropertyAccessor implementations
│   │   ├── KeyPathStrings.swift         # KeyPath → string conversion
│   │   └── RealmCollectionImpl.swift    # Shared protocol extension for all collection types
│   │
│   └── Tests/                           # Swift SDK test suite (XCTest)
│
├── include/                             # Public C++ headers (empty in repo; from realm-core)
├── Configuration/                       # Xcode build configurations (.xcconfig)
├── docs/                                # Documentation assets
├── plugin/                              # Xcode source editor plugin
├── scripts/                             # Build & CI scripts
├── contrib/                             # Contributing resources
├── .build/                              # SPM build artifacts (gitignored)
└── output_docs/                         # Generated analysis documents
```

### Key Responsibility Mapping

| Layer | Directory | Responsibility |
|-------|-----------|----------------|
| **Public Swift API** | `RealmSwift/` | Model definition, queries, transactions, SwiftUI/Combine |
| **Swift Internals** | `RealmSwift/Impl/` | Property bridging, schema discovery, type conformances |
| **ObjC++ Bridge** | `Realm/` | Memory management, KVO, object accessors, query translation |
| **C++ Core** | `realm-core` (SPM dep) | Storage engine, B+tree, MVCC, file format, encryption |
| **Build Config** | `Configuration/` | Xcode build settings per platform/config |

---

## 2. Main Public APIs / Entry Points

### 2.1 Opening a Realm

```swift
// Synchronous — opens/creates file at default path
let realm = try Realm()

// With custom configuration
let config = Realm.Configuration(
    fileURL: myFileURL,
    encryptionKey: myKey,
    schemaVersion: 3,
    migrationBlock: { migration, oldVersion in /* ... */ }
)
let realm = try Realm(configuration: config)

// Asynchronous (background thread open)
let realm = try await Realm(configuration: config)

// Actor-isolated (Swift Concurrency)
let realm = try await Realm(configuration: config, actor: myActor)
```

**Key Types:**
| Type | File | Role |
|------|------|------|
| `Realm` (struct) | `RealmSwift/Realm.swift` | Main entry point; manages lifecycle, transactions, queries |
| `Realm.Configuration` (struct) | `RealmSwift/RealmConfiguration.swift` | File URL, encryption, schema version, migration, compaction |
| `RLMRealm` (ObjC class) | `Realm/RLMRealm.h` | ObjC backing for `Realm`; wraps C++ `SharedRealm` |

### 2.2 Defining Models

```swift
// Modern @Persisted-based model
class Dog: Object {
    @Persisted(primaryKey: true) var _id: ObjectId
    @Persisted var name: String
    @Persisted var age: Int
    @Persisted var owner: Person?               // To-one relationship
    @Persisted var vaccines: List<String>        // Primitive list
    @Persisted(originProperty: "dogs") var owners: LinkingObjects<Person>  // Backlinks
}

// Embedded (owned) object
class Address: EmbeddedObject {
    @Persisted var street: String
    @Persisted var city: String
}
```

**Key Types:**
| Type | File | Role |
|------|------|------|
| `Object` | `RealmSwift/Object.swift` | Base class for top-level persisted models |
| `EmbeddedObject` | `RealmSwift/EmbeddedObject.swift` | Base class for owned, non-top-level models |
| `@Persisted<T>` | `RealmSwift/PersistedProperty.swift` | Property wrapper for all managed properties |
| `List<T>` | `RealmSwift/List.swift` | Ordered to-many relationship / primitive list |
| `Map<K, V>` | `RealmSwift/Map.swift` | Key-value container (String keys) |
| `MutableSet<T>` | `RealmSwift/MutableSet.swift` | Unordered unique collection |
| `LinkingObjects<T>` | `RealmSwift/LinkingObjects.swift` | Back-reference (inverse relationship) |
| `Projection<Root>` | `RealmSwift/Projection.swift` | Read-only view-model projection over an Object |

### 2.3 CRUD Operations

```swift
// CREATE
try realm.write {
    let dog = Dog(value: ["name": "Rex", "age": 3])
    realm.add(dog)
    
    // Or type-safe create
    let dog2 = realm.create(Dog.self, value: ["name": "Fido", "age": 5])
}

// READ
let allDogs = realm.objects(Dog.self)                    // Results<Dog>
let puppies = allDogs.where { $0.age < 2 }              // Type-safe query
let sorted = allDogs.sorted(byKeyPath: "name")           // Sorted results
let specificDog = realm.object(ofType: Dog.self, forPrimaryKey: id)

// UPDATE
try realm.write {
    dog.name = "Rex Updated"
    dog.age += 1
}

// Async write
try await realm.asyncWrite {
    dog.age += 1
}

// DELETE
try realm.write {
    realm.delete(dog)
    // or realm.deleteAll()
}
```

**Key Methods:**
| Method | On Type | Description |
|--------|---------|-------------|
| `realm.add(_:update:)` | `Realm` | Insert or upsert an object |
| `realm.create(_:value:update:)` | `Realm` | Type-safe creation |
| `realm.delete(_:)` | `Realm` | Delete single object or collection |
| `realm.deleteAll()` | `Realm` | Remove all objects |
| `realm.objects(_:)` | `Realm` | Query all objects of a type |
| `realm.object(ofType:forPrimaryKey:)` | `Realm` | Primary key lookup |
| `realm.write { }` | `Realm` | Synchronous write transaction |
| `realm.asyncWrite { }` | `Realm` | Async write (Swift Concurrency) |
| `realm.beginWrite()` / `commitWrite()` | `Realm` | Manual transaction control |

### 2.4 Query System

```swift
// Type-safe query via Query<T> builder
let results = realm.objects(Dog.self)
    .where { $0.age > 3 && $0.name.contains("Rex") }
    .sorted(byKeyPath: "age", ascending: false)

// NSPredicate-based query
let results = realm.objects(Dog.self).filter("age > %d", 3)

// KeyPath-based sort
let results = realm.objects(Dog.self).sorted(by: \Dog.age)

// Sectioned results
let sectioned = realm.objects(Dog.self)
    .sectioned(by: \Dog.age, sortDescriptors: [SortDescriptor(keyPath: \Dog.name)])
```

**Key Types:**
| Type | File | Role |
|------|------|------|
| `Results<T>` | `RealmSwift/Results.swift` | Lazily-evaluated, auto-updating query result |
| `Query<T>` | `RealmSwift/Query.swift` | Type-safe query builder (KeyPath-based predicates) |
| `SortDescriptor` | `RealmSwift/SortDescriptor.swift` | Sort specification |
| `RealmCollection` (protocol) | `RealmSwift/RealmCollection.swift` | Shared API for List, Results, MutableSet, etc. |
| `SectionedResults` | `RealmSwift/SectionedResults.swift` | Grouped query results |

### 2.5 Observation & Reactivity

```swift
// Object observation (property-level changes)
let token = dog.observe { change in
    switch change {
    case .change(let object, let properties): // ...
    case .deleted(let object): // ...
    case .error(let error): // ...
    }
}

// Collection observation
let token = realm.objects(Dog.self).observe { changes in
    switch changes {
    case .initial(let results): // ...
    case .update(let results, let deletions, let insertions, let modifications): // ...
    case .error(let error): // ...
    }
}

// SwiftUI property wrappers
@ObservedResults(Dog.self) var dogs
@ObservedRealmObject var selectedDog: Dog

// Combine publishers
let cancellable = dog.publisher.sink { updatedDog in /* ... */ }
let changeset = dog.changesetPublisher.sink { change in /* ... */ }
```

**Key Types:**
| Type | File | Role |
|------|------|------|
| `NotificationToken` | (ObjC bridge) | Subscription handle; cancels on dealloc |
| `ObjectChange<T>` | `RealmSwift/Object.swift` | Enum: `.change`, `.deleted`, `.error` |
| `RealmCollectionChange<T>` | `RealmSwift/RealmCollection.swift` | Enum: `.initial`, `.update`, `.error` |
| `@ObservedResults` | `RealmSwift/SwiftUI.swift` | SwiftUI DynamicProperty for query results |
| `@ObservedRealmObject` | `RealmSwift/SwiftUI.swift` | SwiftUI DynamicProperty for single object |
| `RealmPublishers.*` | `RealmSwift/Combine.swift` | Combine publishers for all reactive types |

### 2.6 Thread Safety

```swift
// ThreadSafeReference — explicit cross-thread transport
let threadSafeRef = ThreadSafeReference(to: dog)
DispatchQueue.global().async {
    let bgRealm = try Realm()
    guard let bgDog = bgRealm.resolve(threadSafeRef) else { return }
    try bgRealm.write { bgDog.age += 1 }
}

// @ThreadSafe property wrapper (convenience)
@ThreadSafe var threadSafeDog: Dog?

// Frozen objects (immutable snapshots)
let frozenDog = dog.freeze()  // Can be read from any thread
let liveDog = frozenDog.thaw() // Back to thread-confined live version
```

### 2.7 Migration

```swift
let config = Realm.Configuration(
    schemaVersion: 2,
    migrationBlock: { migration, oldSchemaVersion in
        if oldSchemaVersion < 1 {
            migration.enumerateObjects(ofType: "Dog") { oldObj, newObj in
                newObj?["name"] = oldObj?["name"] ?? "Unknown"
            }
        }
        if oldSchemaVersion < 2 {
            migration.renameProperty(onType: "Dog", from: "years", to: "age")
        }
    }
)
```

---

## 3. High-Level Data Flow

### 3.1 CRUD Data Flow — App → Models → Disk

The following diagram traces the full lifecycle of a write operation from application code through the Swift API, ObjC++ bridge, and into the Realm Core storage engine.

```mermaid
flowchart TD
    subgraph APP["📱 Application Layer"]
        A["App Code<br><code>realm.write { dog.name = 'Rex' }</code>"]
    end

    subgraph SWIFT["🟢 RealmSwift Layer (Pure Swift)"]
        B["Realm.write(_:)<br><i>RealmSwift/Realm.swift</i>"]
        C["RLMRealm.beginWriteTransaction()<br><i>Bridge to ObjC</i>"]
        D["@Persisted setter<br><i>PersistedProperty.swift</i>"]
        E["Persisted.set(_:value:)<br><i>→ _Persistable._rlmSetProperty()</i>"]
    end

    subgraph OBJC["🔷 ObjC++ Bridge Layer (Realm/)"]
        F["RLMSetSwiftProperty*()<br><i>RLMSwiftValueStorage.mm</i>"]
        G["RLMObjectBase → objc property<br><i>RLMAccessor.mm / RLMObservation.mm</i>"]
        H["realm::Object::set_property_value()<br><i>C++ binding</i>"]
    end

    subgraph CORE["⚙️ Realm Core (C++ — realm-core dep)"]
        I["SharedGroup::promote_to_write()<br><i>Begin transaction</i>"]
        J["Table::set_string/int/…()<br><i>B+Tree node update</i>"]
        K["Write log entry<br><i>MVCC versioning</i>"]
        L["SharedGroup::commit_and_continue_as_read()<br><i>Commit transaction</i>"]
    end

    subgraph DISK["💾 Persistence"]
        M[("Realm File (.realm)<br><i>Memory-mapped B+Tree<br>Encrypted optional</i>")]
    end

    %% Main flow with thicker lines
    A ==> B
    B ==> C
    C ==> D
    D ==> E
    E ==> F
    F ==> G
    G ==> H
    H ==> J
    
    %% Transaction control flow
    C -.-> I
    I -.-> J
    J -.-> K
    K -.-> L
    L -.-> M
    
    %% Styling for better visual distinction
    style APP fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style SWIFT fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    style OBJC fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style CORE fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style DISK fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
```

### 3.2 Read / Query Data Flow

```mermaid
flowchart LR
    subgraph APP["📱 Application Layer"]
        A["realm.objects(Dog.self)<br>.where { $0.age > 3 }"]
    end

    subgraph SWIFT["🟢 RealmSwift Layer"]
        B["Realm.objects(_:)<br>→ RLMRealm.objects()"]
        C["Results<Dog><br><i>Lazily evaluated</i>"]
        D["Query<Dog>.predicate<br><i>NSPredicate construction</i>"]
    end

    subgraph OBJC["🔷 ObjC++ Bridge Layer"]
        E["RLMResults<br><i>RLMResults.mm</i>"]
        F["RLMQueryUtil<br><i>NSPredicate → core Query</i>"]
    end

    subgraph CORE["⚙️ Realm Core Layer"]
        G["Table::where()<br><i>Core query engine</i>"]
        H["Lazy evaluation<br><i>B+Tree traversal</i>"]
    end

    subgraph DISK["💾 Persistence Layer"]
        I[(".realm file<br><i>Memory-mapped B+Tree</i>")]
    end

    %% Main query flow
    A ==> B
    B ==> C
    C ==> D
    D ==> E
    E ==> F
    F ==> G
    G ==> H
    
    %% Data access flow (lazy evaluation)
    H -. "On first access<br>(count, iteration, etc.)" .-> I
    
    %% Styling for better visual distinction
    style APP fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style SWIFT fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    style OBJC fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style CORE fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style DISK fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    
    %% Legend
    subgraph LEGEND["Flow Legend"]
        L1["==> : Synchronous call"]
        L2["-.-> : Lazy/Deferred access"]
    end
```

### 3.3 Architecture Overview Diagram

```mermaid
flowchart TB
    %% Layer 1: UI/Framework Integration
    subgraph L1["🎨 UI & Framework Integration"]
        direction LR
        SWIFTUI["SwiftUI<br>@ObservedResults, @ObservedRealmObject"]
        COMBINE["Combine<br>valuePublisher, changesetPublisher"]
    end
    
    %% Layer 2: Public Swift API
    subgraph L2["🟢 Public Swift API (RealmSwift/)"]
        direction TB
        subgraph L2A["Core Types"]
            REALM["Realm<br>write/asyncWrite, add/create/delete"]
            CONFIG["Configuration<br>fileURL, encryptionKey, schemaVersion"]
            OBJECT["Object / EmbeddedObject<br>@Persisted properties"]
        end
        
        subgraph L2B["Query System"]
            QUERY["Query<T><br>Type-safe predicates"]
            RESULTS["Results<T><br>filter, sorted, distinct"]
        end
        
        subgraph L2C["Collections"]
            LIST["List<T>"]
            MAP["Map<K,V>"]
            SET["MutableSet<T>"]
            LINKING["LinkingObjects<T>"]
        end
        
        subgraph L2D["Utilities"]
            MIGRATION["Migration"]
            THREADSAFE["ThreadSafeReference"]
            NOTIFICATIONS["Notifications"]
            PROJECTION["Projection<R>"]
        end
    end
    
    %% Layer 3: Swift Internals
    subgraph L3["🔒 Swift Internals (RealmSwift/Impl/)"]
        direction LR
        PERSISTABLE["_Persistable<br>_rlmGetProperty/_rlmSetProperty"]
        BRIDGEABLE["_ObjcBridgeable<br>Swift ↔ ObjC conversion"]
        SCHEMA_DISC["SchemaDiscovery<br>Mirror introspection"]
        TYPE_CONF["BasicTypes/ComplexTypes<br>Type conformances"]
    end
    
    %% Layer 4: ObjC++ Bridge
    subgraph L4["🔷 ObjC++ Bridge (Realm/)"]
        direction TB
        subgraph L4A["Core Management"]
            RLMREALM["RLMRealm<br>Transaction management"]
            RLMOBJECT["RLMObject / RLMObjectBase<br>KVO accessors"]
        end
        
        subgraph L4B["Schema & Properties"]
            RLMSCHEMA["RLMSchema / RLMObjectSchema"]
            RLMPROPERTY["RLMProperty"]
        end
        
        subgraph L4C["Collections & Query"]
            RLMRESULTS["RLMResults / RLMArray"]
            RLMSET["RLMSet / RLMDictionary"]
            RLMQUERY["RLMQueryUtil<br>NSPredicate → Query"]
        end
        
        subgraph L4D["Infrastructure"]
            RLMACCESSOR["RLMAccessor<br>Dynamic getter/setter"]
            RLMOBSERVATION["RLMObservation<br>Change tracking"]
        end
    end
    
    %% Layer 5: Realm Core
    subgraph L5["⚙️ Realm Core C++ (realm-core)"]
        direction LR
        SHAREDGROUP["SharedGroup<br>MVCC versioning"]
        TABLE_GROUP["Table / Group<br>B+Tree storage"]
        QUERY_ENGINE["Query Engine<br>Predicate evaluation"]
        ENCRYPTION["Encryption<br>AES-256-CBC"]
        FILE_FORMAT["File Format<br>Memory-mapped I/O"]
    end
    
    %% Layer 6: Storage
    subgraph L6["💾 On-Disk Storage"]
        REALM_FILE[("default.realm<br>B+Tree file format<br>Optional encryption<br>MVCC snapshots")]
    end
    
    %% Connections between layers
    %% Layer 1 → Layer 2
    SWIFTUI --> REALM
    COMBINE --> REALM
    
    %% Layer 2 internal connections
    REALM --> QUERY
    REALM --> RESULTS
    REALM --> LIST
    REALM --> MAP
    REALM --> SET
    CONFIG --> REALM
    OBJECT --> REALM
    
    %% Layer 2 → Layer 3
    REALM --> PERSISTABLE
    OBJECT --> SCHEMA_DISC
    QUERY --> BRIDGEABLE
    RESULTS --> TYPE_CONF
    LIST --> TYPE_CONF
    MAP --> TYPE_CONF
    SET --> TYPE_CONF
    
    %% Layer 3 → Layer 4
    PERSISTABLE --> RLMOBJECT
    BRIDGEABLE --> RLMOBJECT
    SCHEMA_DISC --> RLMSCHEMA
    TYPE_CONF --> RLMRESULTS
    
    %% Layer 2 → Layer 4 (direct)
    REALM --> RLMREALM
    CONFIG --> RLMREALM
    MIGRATION --> RLMREALM
    THREADSAFE --> RLMREALM
    NOTIFICATIONS --> RLMOBSERVATION
    
    %% Layer 4 → Layer 5
    RLMREALM --> SHAREDGROUP
    RLMOBJECT --> TABLE_GROUP
    RLMSCHEMA --> TABLE_GROUP
    RLMRESULTS --> QUERY_ENGINE
    RLMQUERY --> QUERY_ENGINE
    RLMOBSERVATION --> SHAREDGROUP
    RLMACCESSOR --> TABLE_GROUP
    
    %% Layer 5 → Layer 6
    SHAREDGROUP --> REALM_FILE
    TABLE_GROUP --> REALM_FILE
    ENCRYPTION --> REALM_FILE
    FILE_FORMAT --> REALM_FILE
    
    %% Styling for layers
    style L1 fill:#fce4ec,stroke:#c2185b,stroke-width:3px
    style L2 fill:#e8f5e8,stroke:#2e7d32,stroke-width:3px
    style L3 fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    style L4 fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style L5 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style L6 fill:#e0f2f1,stroke:#00695c,stroke-width:3px
```

### 3.4 Schema Discovery Flow

When a Realm is first opened, the framework must discover the model schema from Swift type metadata:

```mermaid
sequenceDiagram
    box rgb(240, 248, 255) Application
    participant App as 📱 App
    participant Realm as 🟢 Realm struct
    end
    
    box rgb(230, 240, 255) Bridge Layer
    participant RLMRealm as 🔷 RLMRealm (ObjC++)
    end
    
    box rgb(240, 255, 240) Schema Discovery
    participant SchemaDisc as 🔍 SchemaDiscovery.swift
    participant Mirror as 🔮 Swift Mirror
    end
    
    box rgb(245, 240, 255) Core Engine
    participant Core as ⚙️ Realm Core C++
    end

    App->>Realm: Realm(configuration: config)
    Realm->>RLMRealm: RLMRealm(configuration:)
    
    Note over RLMRealm,SchemaDisc: Schema Discovery Phase
    
    RLMRealm->>SchemaDisc: ObjectUtil.getSwiftProperties(cls)
    
    alt Modern @Persisted properties
        SchemaDisc->>SchemaDisc: getModernProperties(object)
        SchemaDisc->>Mirror: Mirror(reflecting: object).children
        loop Each @Persisted property
            Mirror-->>SchemaDisc: (label, value: DiscoverablePersistedProperty)
            SchemaDisc->>SchemaDisc: Create RLMProperty
            Note right of SchemaDisc: • Type from _rlmType<br>• Indexed/PrimaryKey flags<br>• swiftIvar offset
        end
    else Legacy @objc dynamic properties
        SchemaDisc->>SchemaDisc: getLegacyProperties(object, cls)
        Note right of SchemaDisc: Uses ObjC runtime introspection<br>(class_getProperty, ivar offsets)
    end
    
    SchemaDisc-->>RLMRealm: [RLMProperty] array
    RLMRealm->>RLMRealm: Build RLMSchema
    RLMRealm->>Core: Create/update tables in SharedGroup
    Core-->>RLMRealm: ✅ Tables ready
    RLMRealm-->>Realm: RLMRealm instance
    Realm-->>App: ✅ Realm instance ready
```

### 3.5 Write Transaction Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Closed
    
    Closed --> ReadVersion: open()
    ReadVersion --> Closed: close()
    
    ReadVersion --> WriteTransaction: beginWrite() / write { }
    
    state WriteTransaction {
        [*] --> Active
        Active --> Modifying: set/add/delete
        Modifying --> Modifying: More modifications
        Modifying --> Active: No modifications
        Active --> Committed: commitWrite()
        Active --> Cancelled: cancelWrite()
    }
    
    WriteTransaction --> ReadVersion: Committed
    WriteTransaction --> ReadVersion: Cancelled
    
    ReadVersion --> Notified: Auto-refresh / refresh()
    Notified --> ReadVersion: Notifications delivered
    
    ReadVersion --> Frozen: freeze()
    Frozen --> Thawed: thaw()
    Thawed --> ReadVersion
    
    ReadVersion --> Invalidated: invalidate()
    Invalidated --> [*]
    
    ReadVersion --> [*]: close()
    
    %% Styling for states
    note right of Closed
        Realm file closed
        No active connections
    end note
    
    note right of ReadVersion
        Read-only snapshot
        Auto-refresh enabled
        Can observe changes
    end note
    
    note right of WriteTransaction
        Exclusive write lock
        MVCC version created
        Changes buffered
    end note
    
    note right of Frozen
        Immutable snapshot
        Thread-safe
        No auto-refresh
    end note
    
    note right of Invalidated
        Realm no longer usable
        All objects invalidated
        Must re-open
    end note
```

---

## 4. Component Summary

### 4.1 Persistence Layer Architecture

| Component | Technology | File(s) | Purpose |
|-----------|-----------|---------|---------|
| **Storage Engine** | C++ (realm-core) | SPM dependency | B+Tree columnar storage, MVCC, memory-mapped I/O |
| **Encryption** | C++ (AES-256) | realm-core | Transparent on-disk encryption |
| **ObjC++ Bridge** | Objective-C++ | `Realm/*.mm` | Wraps C++ core; provides ObjC API |
| **Swift API** | Swift 5.10/6 | `RealmSwift/*.swift` | Type-safe, protocol-oriented Swift layer |
| **Schema Discovery** | Swift runtime | `Impl/SchemaDiscovery.swift` | Mirror + ObjC runtime introspection |
| **Property Access** | Swift generics | `Impl/BasicTypes.swift`, `ComplexTypes.swift` | Per-type `_rlmGetProperty` / `_rlmSetProperty` |
| **Query Builder** | Swift KeyPaths | `Query.swift` | `Query<T>` builds `NSPredicate` from closures |
| **Notifications** | KVO + callbacks | `RLMObservation.mm`, `Combine.swift` | Property-level & collection-level change tracking |
| **SwiftUI** | Property wrappers | `SwiftUI.swift` | `@ObservedResults`, `@ObservedRealmObject` |
| **Thread Safety** | `ThreadSafeReference` | `ThreadSafeReference.swift` | Explicit cross-thread transport; frozen snapshots |

### 4.2 Supported Property Types

| Category | Types |
|----------|-------|
| **Integer** | `Int`, `Int8`, `Int16`, `Int32`, `Int64` |
| **Floating** | `Float`, `Double` |
| **Boolean** | `Bool` |
| **String** | `String` |
| **Binary** | `Data` |
| **Date/Time** | `Date` |
| **Decimal** | `Decimal128` |
| **Identity** | `ObjectId`, `UUID` |
| **Mixed** | `AnyRealmValue` |
| **Enums** | Any `PersistableEnum` (RawRepresentable, CaseIterable) |
| **Relationships** | `Object?` (to-one), `List<Object>` (to-many), `Map<String, Object?>` |
| **Embedded** | `EmbeddedObject?`, `List<EmbeddedObject>` |
| **Backlinks** | `LinkingObjects<Object>` |
| **Collections** | `List<T>`, `MutableSet<T>`, `Map<String, T>` (primitives or objects) |
| **Optional** | `Optional<T>` for all above (where applicable) |

### 4.3 Transaction Models

| Mode | API | Thread | Use Case |
|------|-----|--------|----------|
| **Sync write** | `realm.write { }` | Calling thread | Simple CRUD |
| **Manual sync** | `beginWrite()` + `commitWrite()` | Calling thread | Complex multi-step writes |
| **Async write** | `realm.asyncWrite { }` (async/await) | Actor-isolated | Swift Concurrency |
| **Async transaction** | `beginAsyncWrite()` + `commitAsyncWrite()` | Background | Non-blocking UI |

---

## 5. Design Patterns & Observations

### 5.1 Layered Architecture Pattern

The framework follows a strict **three-layer architecture**:

1. **Swift API Layer** (`RealmSwift/`) — Type-safe, protocol-oriented, zero ObjC exposure to consumers
2. **ObjC++ Bridge Layer** (`Realm/`) — Translates Swift/ObjC semantics to C++ core calls
3. **C++ Core** (`realm-core` via SPM) — High-performance storage engine

This separation means the Swift layer is a **thin wrapper** that adds type safety, KeyPath-based queries, and Swift Concurrency support without reimplementing any persistence logic.

### 5.2 Property Wrapper Pattern (`@Persisted`)

The `@Persisted<T>` property wrapper is the central abstraction for model properties:

- **Schema discovery** — At Realm open time, `Mirror` introspection finds all `@Persisted` children and builds `RLMProperty` descriptors
- **Type bridging** — Each supported type conforms to `_Persistable`, providing `_rlmGetProperty` / `_rlmSetProperty` static methods
- **Accessor injection** — The ObjC layer installs custom `PersistedPropertyAccessor` subclasses for KVO-compliant get/set
- **Cached storage** — Collection types (`List`, `Map`, `MutableSet`) are cached on the `@Persisted` storage to avoid re-creating wrapper objects

### 5.3 MVCC Concurrency Model

Realm uses **Multi-Version Concurrency Control (MVCC)**:

- Readers never block writers; writers never block readers
- Each thread gets its own snapshot (version) of the data
- Write transactions create a new version; commit makes it visible
- Frozen objects capture a version that never auto-updates
- `maximumNumberOfActiveVersions` can be set to detect unbounded version growth

### 5.4 Notification Pipeline

```
Core C++ (change notification)
  → RLMObservation.mm (KVO + callback)
    → RealmSwift (NotificationToken, ObjectChange<T>, RealmCollectionChange<T>)
      → Combine (RealmPublishers.Value, ChangesetPublisher)
        → SwiftUI (ObservableStorage, @ObservedResults, @ObservedRealmObject)
```

---

*Generated as part of the Realm Swift Community project analysis.*
