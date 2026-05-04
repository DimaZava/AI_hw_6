# Error Handling & Edge Cases in Realm Swift

## Overview

This document audits error paths across CRUD operations in the Realm Swift SDK, covering common failures, error propagation patterns, recovery mechanisms, and provides XCTest case examples for failure modes.

## 1. Common Failure Modes

### 1.1 File System Errors
- **Disk full** (`RLMErrorOutOfDiskSpace`): Write operations fail when storage is exhausted
- **File permission denied** (`RLMErrorFilePermissionDenied`): Insufficient permissions to access Realm file
- **File not found** (`RLMErrorFileNotFound`): Realm file missing when opening read-only
- **File access error** (`RLMErrorFileAccess`): General I/O failures (e.g., device removed)
- **File exists** (`RLMErrorFileExists`): Attempt to create a file that already exists

### 1.2 Schema & Migration Errors
- **Schema mismatch** (`RLMErrorSchemaMismatch`): Schema version changed without migration
- **File format upgrade required** (`RLMErrorFileFormatUpgradeRequired`): Core upgrade needed but disabled
- **Unsupported file format version** (`RLMErrorUnsupportedFileFormatVersion`): File written by newer/older incompatible version

### 1.3 Constraint Violations
- **Primary key uniqueness**: Attempt to insert duplicate primary key with `add:` (vs `addOrUpdate:`)
- **Embedded object constraints**: Attempt to delete embedded object directly
- **Invalid object relationships**: Linking to wrong object type or invalid objects

### 1.4 Resource Exhaustion
- **Address space exhausted** (`RLMErrorAddressSpaceExhausted`): Cannot mmap Realm file
- **Incompatible lock file** (`RLMErrorIncompatibleLockFile`): Architecture mismatch between processes

### 1.5 Database Integrity
- **Invalid database** (`RLMErrorInvalidDatabase`): File corruption, wrong encryption key, or non-Realm file
- **Incompatible histories** (`RLMErrorIncompatibleHistories`): Local vs sync Realm confusion

## 2. Error Propagation Patterns

### 2.1 Objective-C APIs
- **Recoverable errors**: Use `NSError **` pattern (e.g., `+[RLMRealm realmWithConfiguration:error:]`)
- **Programming errors**: Throw `NSException` via `@throw RLMException(...)`
- **Error translation**: C++ exceptions → NSError via `RLMRealmTranslateException()`

```objc
// Example: Opening Realm with error parameter
NSError *error;
RLMRealm *realm = [RLMRealm realmWithConfiguration:config error:&error];
if (!realm) {
    // Handle error
    NSLog(@"Failed to open Realm: %@", error);
}
```

### 2.2 Swift APIs
- **Recoverable errors**: Use `throws` (Swift automatically bridges `NSError` to `Error`)
- **Programming errors**: `fatalError`, `precondition`, or `assert` for contract violations
- **Result types**: Async operations use completion handlers with `Result<T, Error>`

```swift
// Example: Swift throwing API
do {
    let realm = try Realm(configuration: config)
} catch Realm.Error.schemaMismatch {
    // Handle schema mismatch
} catch Realm.Error.fileNotFound {
    // Handle missing file
} catch {
    // Catch-all
}
```

### 2.3 Async Operations
- **Completion blocks**: Accept `(NSError *)` parameter (nullable for success)
- **Swift async/await**: Errors thrown from async methods

```objc
// Example: Async write completion
[realm commitAsyncWriteTransaction:^(NSError *error) {
    if (error) {
        NSLog(@"Async write failed: %@", error);
    }
}];
```

### 2.4 Error Conversion
The `RLMSetErrorOrThrow()` function implements the dual error propagation pattern:

```objc
void RLMSetErrorOrThrow(NSError *error, NSError **outError) {
    if (outError) {
        *outError = error;  // Return via out parameter
    } else {
        @throw RLMException(error.localizedDescription, @{NSUnderlyingErrorKey: error});
    }
}
```

## 3. Recovery Mechanisms

### 3.1 Disk Space Exhaustion
- **Immediate retry**: After freeing disk space
- **Alternative storage**: Move Realm to location with available space
- **Compaction**: Reduce file size with `-[RLMRealm compact]`

### 3.2 Schema Mismatch
- **Migration**: Provide migration block in configuration
- **Delete and recreate**: Set `deleteRealmIfMigrationNeeded = YES`
- **Read-only fallback**: Open in read-only mode if schema is compatible

### 3.3 Constraint Violations
- **Upsert semantics**: Use `addOrUpdateObject:` instead of `addObject:`
- **Validation**: Check constraints before write transaction
- **Batch recovery**: Use `addOrUpdateObjectsFromArray:`

### 3.4 File Permission Issues
- **Directory creation**: Ensure parent directory exists with correct permissions
- **File ownership**: Check file ownership in sandboxed environments
- **Fallback location**: Use application support directory instead of documents

### 3.5 Database Corruption
- **Backup restoration**: From cloud sync or local backup
- **Compaction repair**: `compact` may repair some corruption
- **Seed file fallback**: Use `seedFilePath` to restore from bundled copy

## 4. XCTest Case Examples

### 4.1 Testing Disk Full Scenario
```objc
// Realm/Tests/RealmTests.mm (conceptual example)
- (void)testWriteFailsWhenDiskFull {
    // Simulate disk full by setting up a filesystem with no free space
    // This would require mocking or using a custom file system driver
    // In practice, this is tested via integration tests
    
    RLMRealmConfiguration *config = [RLMRealmConfiguration defaultConfiguration];
    config.fileURL = [NSURL fileURLWithPath:@"/tmp/test_no_space.realm"];
    
    NSError *error;
    RLMRealm *realm = [RLMRealm realmWithConfiguration:config error:&error];
    XCTAssertNotNil(realm);
    
    [realm beginWriteTransaction];
    // Write enough data to exhaust disk space
    for (int i = 0; i < 100000; i++) {
        [StringObject createInRealm:realm withValue:@[@"test"]];
    }
    
    XCTAssertFalse([realm commitWriteTransaction:&error]);
    XCTAssertNotNil(error);
    XCTAssertEqual(error.code, RLMErrorOutOfDiskSpace);
}
```

### 4.2 Testing Schema Mismatch
```objc
// Realm/Tests/MigrationTests.mm (adapted)
- (void)testSchemaMismatchThrowsError {
    RLMRealmConfiguration *config = [RLMRealmConfiguration defaultConfiguration];
    
    // Create Realm with version 0
    config.schemaVersion = 0;
    config.migrationBlock = nil;
    @autoreleasepool {
        RLMRealm *realm = [RLMRealm realmWithConfiguration:config error:nil];
        [realm transactionWithBlock:^{
            [StringObject createInRealm:realm withValue:@[@"test"]];
        }];
    }
    
    // Try to open with version 1 without migration
    config.schemaVersion = 1;
    config.deleteRealmIfMigrationNeeded = NO;
    
    NSError *error;
    RLMRealm *realm = [RLMRealm realmWithConfiguration:config error:&error];
    XCTAssertNil(realm);
    XCTAssertNotNil(error);
    XCTAssertEqual(error.code, RLMErrorSchemaMismatch);
}
```

### 4.3 Testing Primary Key Constraint
```objc
// Realm/Tests/ObjectCreationTests.mm (conceptual)
- (void)testDuplicatePrimaryKeyThrows {
    RLMRealm *realm = [RLMRealm defaultRealm];
    
    [realm beginWriteTransaction];
    
    // Create first object with primary key
    PrimaryStringObject *obj1 = [PrimaryStringObject createInRealm:realm 
                                                        withValue:@[@"key1", @"value1"]];
    
    // Attempt to create second object with same primary key
    XCTAssertThrows([PrimaryStringObject createInRealm:realm 
                                            withValue:@[@"key1", @"value2"]]);
    
    [realm cancelWriteTransaction];
}

- (void)testDuplicatePrimaryKeyWithAddOrUpdateSucceeds {
    RLMRealm *realm = [RLMRealm defaultRealm];
    
    [realm beginWriteTransaction];
    
    PrimaryStringObject *obj1 = [[PrimaryStringObject alloc] initWithValue:@[@"key1", @"value1"]];
    [realm addObject:obj1];
    
    PrimaryStringObject *obj2 = [[PrimaryStringObject alloc] initWithValue:@[@"key1", @"value2"]];
    [realm addOrUpdateObject:obj2];  // Should update obj1, not throw
    
    XCTAssertEqual([PrimaryStringObject allObjectsInRealm:realm].count, 1);
    PrimaryStringObject *fetched = [PrimaryStringObject objectInRealm:realm forPrimaryKey:@"key1"];
    XCTAssertEqualObjects(fetched.stringCol, @"value2");
    
    [realm commitWriteTransaction];
}
```

### 4.4 Testing File Permission Errors
```objc
// Realm/Tests/RealmTests.mm (adapted from existing tests)
- (void)testReadOnlyFilePermissionError {
    RLMRealmConfiguration *config = [RLMRealmConfiguration defaultConfiguration];
    
    // Create a read-only Realm
    config.readOnly = YES;
    
    // Remove write permission from file
    NSURL *fileURL = config.fileURL;
    NSDictionary *attrs = @{NSFilePosixPermissions: @0444};  // Read-only
    XCTAssertTrue([[NSFileManager defaultManager] setAttributes:attrs 
                                                   ofItemAtPath:fileURL.path error:nil]);
    
    NSError *error;
    RLMRealm *realm = [RLMRealm realmWithConfiguration:config error:&error];
    
    // Should succeed because we're opening read-only
    XCTAssertNotNil(realm);
    XCTAssertNil(error);
    
    // Try to write (should throw)
    [realm beginWriteTransaction];
    XCTAssertThrows([StringObject createInRealm:realm withValue:@[@"test"]]);
    [realm cancelWriteTransaction];
}
```

### 4.5 Testing Invalid Database
```objc
// Realm/Tests/RealmTests.mm (conceptual)
- (void)testInvalidDatabaseError {
    RLMRealmConfiguration *config = [RLMRealmConfiguration defaultConfiguration];
    
    // Write garbage to the Realm file
    NSData *garbage = [@"Not a Realm file" dataUsingEncoding:NSUTF8StringEncoding];
    [garbage writeToURL:config.fileURL atomically:YES];
    
    NSError *error;
    RLMRealm *realm = [RLMRealm realmWithConfiguration:config error:&error];
    XCTAssertNil(realm);
    XCTAssertNotNil(error);
    XCTAssertEqual(error.code, RLMErrorInvalidDatabase);
}
```

### 4.6 Testing Error Propagation (RLMSetErrorOrThrow)
```objc
// Realm/Tests/UtilTests.mm (actual test)
- (void)testRLMSetErrorOrThrowWithNilErrorPointer {
    NSError *error = [NSError errorWithDomain:RLMErrorDomain 
                                         code:RLMErrorFail 
                                     userInfo:nil];
    XCTAssertThrows(RLMSetErrorOrThrow(error, nil));
}

- (void)testRLMSetErrorOrThrowWithErrorPointer {
    NSError *error = [NSError errorWithDomain:RLMErrorDomain 
                                         code:RLMErrorFail 
                                     userInfo:nil];
    NSError *outError = nil;
    
    XCTAssertNoThrow(RLMSetErrorOrThrow(error, &outError));
    XCTAssertEqualObjects(error, outError);
}
```

## 5. Best Practices for Error Handling

### 5.1 Client Code Recommendations
1. **Always check for errors** when opening Realms or performing migrations
2. **Use appropriate recovery strategies** based on error type
3. **Implement graceful degradation** when persistence fails
4. **Log errors with context** for debugging production issues
5. **Consider user experience** when presenting error messages

### 5.2 Testing Recommendations
1. **Test both success and failure paths** for critical operations
2. **Mock filesystem errors** to test error recovery logic
3. **Use dependency injection** for configurable error conditions
4. **Test edge cases** like disk full, permission changes during operation
5. **Verify error messages** are user-friendly when appropriate

### 5.3 Performance Considerations
1. **Error handling has minimal overhead** in success case
2. **Exception throwing is expensive** - use for truly exceptional conditions
3. **Consider async error handling** for non-blocking user experience
4. **Batch operations** reduce error handling complexity

## 6. Implementation Details

### 6.1 Error Domain and Codes
All Realm errors use the `RLMErrorDomain` domain with codes defined in `RLMError` enum. System errors may use `RLMUnknownSystemErrorDomain` or standard POSIX domains.

### 6.2 Error UserInfo Dictionary
Common keys include:
- `NSFilePathErrorKey`: Path to problematic file
- `NSLocalizedDescriptionKey`: Human-readable description
- `NSUnderlyingErrorKey`: Chained lower-level error
- `RLMErrorCodeNameKey`: String name of error code (debugging)

### 6.3 Swift Error Bridging
Swift automatically bridges `NSError` from `RLMErrorDomain` to `Realm.Error` enum cases. The `Realm.Error` extension provides additional Swift-friendly API.

## 7. Future Considerations

### 7.1 Swift Concurrency
- **Async/await error handling** integration
- **Structured concurrency** with task cancellation
- **Actor-isolated Realms** and error propagation

### 7.2 Improved Recovery
- **Automatic retry mechanisms** for transient errors
- **Better corruption detection** and repair
- **Enhanced migration tools** for schema evolution

### 7.3 Testing Infrastructure
- **Better error injection** for unit tests
- **Filesystem mocking** utilities
- **Integration test suites** for edge cases

---

*Document generated from analysis of Realm Swift Community Edition codebase. Refer to official documentation for API specifics.*