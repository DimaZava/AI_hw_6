# Schema & Model Analysis

> **Scope:** Model definitions, property system, relationships, validation, and comparison with official Realm & SwiftData  
> **Source Files:** `RealmSwift/Object.swift`, `RealmSwift/EmbeddedObject.swift`, `RealmSwift/PersistedProperty.swift`, `RealmSwift/Impl/`

---

## 1. Model Definition System

### 1.1 Model Base Classes

The framework provides two base classes for defining persisted models:

| Base Class | File | Top-Level | Primary Key | Indexed Props | Ownership | Lifecycle |
|------------|------|-----------|-------------|---------------|-----------|-----------|
| **`Object`** | `Object.swift` | ✅ Yes | ✅ Supported | ✅ Supported | Independent | Explicit `delete()` |
| **`EmbeddedObject`** | `EmbeddedObject.swift` | ❌ No | ❌ Not allowed | ❌ Not allowed | Owned by parent | Cascade-deleted with parent |

Both inherit from `RLMObjectBase` (ObjC++), which provides KVO-compliant property accessors, thread confinement, and freeze/thaw support.

```mermaid
classDiagram
    note "Base Objective-C++ class for all Realm objects"
    class RLMObjectBase {
        <<Objective-C++>>
        +isInvalidated: Bool
        +isFrozen: Bool
        +realm: RLMRealm?
        +objectSchema: RLMObjectSchema
        +className() String
        +shouldIncludeInDefaultSchema() Bool
        +freeze() RLMObjectBase
        +thaw() RLMObjectBase?
        +addObserver(_:forKeyPath:options:context:)
        +removeObserver(_:forKeyPath:)
    }
    
    note "Swift base class for top-level persisted models"
    class Object {
        <<Swift>>
        +realm: Realm?
        +objectSchema: ObjectSchema
        +primaryKey() String?
        +ignoredProperties() [String]
        +indexedProperties() [String]
        +propertiesMapping() [String: String]
        +observe(_:) NotificationToken
        +freeze() Self
        +thaw() Self?
        +init()
        +init(value: Any)
        +init(value: Any, schema: RLMSchema)
    }
    
    note "Swift base class for owned, embedded models"
    class EmbeddedObject {
        <<Swift>>
        +realm: Realm?
        +objectSchema: ObjectSchema
        +ignoredProperties() [String]
        +observe(_:) NotificationToken
        +freeze() Self
        +thaw() Self?
        +init()
        +init(value: Any)
    }
    
    note "Dynamic access wrapper for untyped data"
    class DynamicObject {
        <<Swift>>
        +value(forUndefinedKey: String) Any?
        +setValue(_: Any?, forUndefinedKey: String)
        +subscript(dynamicMember: String) Any?
    }
    
    note "Property wrapper for managed properties"
    class Persisted {
        <<Property Wrapper>>
        +wrappedValue: Value
        +projectedValue: Self
        +init(wrappedValue: Value)
        +init(wrappedValue: Value, indexed: Bool)
        +init(wrappedValue: Value, primaryKey: Bool)
        +init(originProperty: String)
    }
    
    note "Collection types for relationships"
    class List~T~ {
        <<Generic Collection>>
        +append(_: T)
        +remove(at: Int)
        +filter(_: NSPredicate) Results~T~
        +sorted(byKeyPath: String) Results~T~
    }
    
    class MutableSet~T~ {
        <<Generic Collection>>
        +insert(_: T)
        +remove(_: T)
        +filter(_: NSPredicate) Results~T~
    }
    
    class Map~K,V~ {
        <<Generic Collection>>
        +subscript(_: K) V?
        +keys: [K]
        +values: [V]
    }
    
    RLMObjectBase <|-- Object : inherits
    RLMObjectBase <|-- EmbeddedObject : inherits
    Object <|-- DynamicObject : inherits
    Object *-- Persisted : contains
    Object *-- List : contains
    Object *-- MutableSet : contains
    Object *-- Map : contains
```

### 1.2 Property Declaration: `@Persisted<T>` Property Wrapper

All managed properties are declared using the `@Persisted` property wrapper (`PersistedProperty.swift`). This is a generic struct parameterized on `Value: _Persistable`.

#### Storage State Machine

The `@Persisted` wrapper internally uses a `PropertyStorage<T>` enum that transitions through five states:

```mermaid
stateDiagram-v2
    [*] --> UnmanagedNoDefault : @Persisted var prop: Type
    [*] --> Unmanaged : @Persisted var prop: Type = value
    
    UnmanagedNoDefault --> Unmanaged : First read access<br>(lazy default applied)
    
    Unmanaged --> UnmanagedObserved : observe() called
    UnmanagedNoDefault --> UnmanagedObserved : observe() called
    
    Unmanaged --> Managed : realm.add(object)<br>Non-collection property
    UnmanagedNoDefault --> Managed : realm.add(object)<br>Non-collection property
    
    Unmanaged --> ManagedCached : realm.add(object)<br>Collection property (List/Map/Set)
    UnmanagedNoDefault --> ManagedCached : realm.add(object)<br>Collection property
    UnmanagedObserved --> ManagedCached : realm.add(object)<br>Collection property
    
    Managed --> ManagedCached : First read of collection type
    
    %% Terminal states
    Managed --> [*] : Object deleted from Realm
    ManagedCached --> [*] : Object deleted from Realm
    UnmanagedObserved --> [*] : Observation token invalidated
    
    %% Styling for states
    note right of UnmanagedNoDefault
        No initial value
        Lazy default on first read
        Stored in Swift property
    end note
    
    note right of Unmanaged
        Has initial value
        Stored in Swift property
        Can be observed
    end note
    
    note right of UnmanagedObserved
        KVO observer active
        Tracks property key
        WillChange/didChange notifications
    end note
    
    note right of Managed
        Managed by Realm
        Reads via _rlmGetProperty
        Writes via _rlmSetProperty
        Thread-confined
    end note
    
    note right of ManagedCached
        Managed + cached wrapper
        Collection types only
        Avoids recreation overhead
        Thread-confined
    end note
```

| State | Description | When |
|-------|-------------|------|
| `.unmanaged(value, indexed, primary)` | Has a user-supplied default value | Init with `= value` |
| `.unmanagedNoDefault(indexed, primary)` | No value yet; lazy default on first access | Init without default |
| `.unmanagedObserved(value, key)` | Unmanaged but KVO-observed; tracks property key for willChange/didChange | After `observe()` on unmanaged object |
| `.managed(key)` | Managed by Realm; reads go through `_rlmGetProperty` | After `realm.add()` |
| `.managedCached(value, key)` | Managed + cached collection (List, Map, MutableSet) | Collection property after `realm.add()` |

### 1.3 `@Persisted` Initializer Variants

| Initializer | Constraint on `Value` | Usage |
|-------------|----------------------|-------|
| `@Persisted var x: T` | — | Basic property (lazy default) |
| `@Persisted var x: T = value` | — | Property with custom default |
| `@Persisted(indexed: true) var x: T` | `T.PersistedType: _Indexable` | Indexed property |
| `@Persisted(wrappedValue: val, indexed: true) var x: T` | `T.PersistedType: _Indexable` | Indexed + default |
| `@Persisted(primaryKey: true) var x: T` | `T.PersistedType: _PrimaryKey` | Primary key |
| `@Persisted(wrappedValue: val, primaryKey: true) var x: T` | `T.PersistedType: _PrimaryKey` | Primary key + default |
| `@Persisted(originProperty: "prop") var x: LinkingObjects<T>` | `T: LinkingObjectsProtocol` | Backlinks |

---

## 2. Property Types

### 2.1 Complete Type Matrix

| Category | Swift Type | Core Type (`RLMPropertyType`) | Optional | Collection Element | Primary Key | Indexed | Default Value |
|----------|-----------|-------------------------------|----------|-------------------|-------------|---------|---------------|
| **Integer** | `Int` | `.int` (0) | ✅ `Int?` | ✅ `List<Int>` | ✅ | ✅ | `0` |
| | `Int8` | `.int` | ✅ `Int8?` | ✅ | ✅ | ✅ | `0` |
| | `Int16` | `.int` | ✅ `Int16?` | ✅ | ✅ | ✅ | `0` |
| | `Int32` | `.int` | ✅ `Int32?` | ✅ | ✅ | ✅ | `0` |
| | `Int64` | `.int` | ✅ `Int64?` | ✅ | ✅ | ✅ | `0` |
| **Float** | `Float` | `.float` (5) | ✅ `Float?` | ✅ | ❌ | ❌ | `0.0` |
| **Double** | `Double` | `.double` (6) | ✅ `Double?` | ✅ | ❌ | ❌ | `0.0` |
| **Bool** | `Bool` | `.bool` (1) | ✅ `Bool?` | ✅ | ❌ | ✅ | `false` |
| **String** | `String` | `.string` (2) | ✅ `String?` | ✅ | ✅ | ✅ | `""` |
| **Binary** | `Data` | `.data` (3) | ✅ `Data?` | ✅ | ❌ | ❌ | `Data()` |
| **Date** | `Date` | `.date` (4) | ✅ `Date?` | ✅ | ❌ | ✅ | `Date()` (epoch) |
| **Decimal** | `Decimal128` | `.decimal128` (11) | ✅ `Decimal128?` | ✅ | ❌ | ❌ | `Decimal128(0)` |
| **ObjectId** | `ObjectId` | `.objectId` (10) | ✅ `ObjectId?` | ✅ | ✅ | ✅ | `ObjectId.generate()` |
| **UUID** | `UUID` | `.UUID` (12) | ✅ `UUID?` | ✅ | ✅ | ✅ | `UUID()` |
| **Mixed** | `AnyRealmValue` | `.any` (9) | ❌ *Not as Optional* | ✅ | ❌ | ❌ | `.none` |
| **Enum** | `PersistableEnum` rawValue type | (raw value type) | ✅ | ✅ | ✅ (Int/String raw) | ✅ | `allCases.first!` |
| **Object** | `Object?` | `.object` (7) | ✅ *Required* | ✅ `List<Object>` | ❌ | ❌ | `nil` |
| **Embedded** | `EmbeddedObject?` | `.object` | ✅ *Required* | ✅ `List<Embedded>` | ❌ | ❌ | `nil` |

### 2.2 Collection Types

| Collection | Swift Type | Key/Element Constraints | Mutable | Ordered | Duplicates |
|------------|-----------|------------------------|---------|---------|------------|
| **List** | `List<Element>` | Any `RealmCollectionValue` | ✅ | ✅ | ✅ Allowed |
| **Set** | `MutableSet<Element>` | Any `RealmCollectionValue` | ✅ | ❌ | ❌ Unique |
| **Map** | `Map<Key, Value>` | Key: `String` only; Value: any `RealmCollectionValue` | ✅ | ❌ | N/A (keyed) |
| **Backlinks** | `LinkingObjects<Element>` | Element: `ObjectBase` | ❌ Read-only | ✅ | N/A |

### 2.3 Custom Persistable Types

The `CustomPersistable` and `FailableCustomPersistable` protocols (`CustomPersistable.swift`) allow mapping any Swift type to a Realm-supported `PersistedType`:

```swift
// Infallible mapping (e.g., URL → String)
extension URL: FailableCustomPersistable {
    typealias PersistedType = String
    init?(persistedValue: String) { self.init(string: persistedValue) }
    var persistableValue: String { absoluteString }
}

// Struct-to-EmbeddedObject mapping (e.g., CGPoint → CGPointObject)
extension CGPoint: CustomPersistable {
    typealias PersistedType = CGPointObject   // EmbeddedObject subclass
    init(persistedValue: CGPointObject) { self.init(x: persistedValue.x, y: persistedValue.y) }
    var persistableValue: CGPointObject { CGPointObject(value: [x, y]) }
}
```

| Protocol | Failable? | Non-optional behavior on failure |
|----------|-----------|----------------------------------|
| `CustomPersistable` | No — must always succeed | N/A |
| `FailableCustomPersistable` | Yes — `init?(persistedValue:)` | **Throws exception** in non-optional context; returns `nil` in optional context |

---

## 3. Relationships

### 3.1 Relationship Types

```mermaid
erDiagram
    %% Top-level objects
    Person {
        string _id PK "ObjectId"
        string name
        int age
    }
    
    Dog {
        string _id PK "ObjectId"
        string name
        string breed
    }
    
    Address {
        string street
        string city
        string zipCode
    }
    
    Tag {
        string name PK
        string category
    }
    
    Contact {
        string type
        string value
    }
    
    %% Relationships
    Person ||--o{ Dog : "owns"
    Person ||--o| Address : "lives at"
    Person ||--o{ Tag : "has tags"
    Person ||--o{ Contact : "has contacts"
    
    Dog }o--|| Person : "owned by"
    
    %% Embedded objects (owned)
    Person ||--o{ EmbeddedAddress : "has addresses"
    EmbeddedAddress ||--|| Person : "belongs to"
    
    %% Self-referential
    Person ||--o| Person : "manager"
    Person }o--|| Person : "managed by"
    
    %% Collection types
    Person ||--o| DogList : "dogs as List"
    DogList ||--o{ Dog : "contains"
    
    Person ||--o| DogSet : "dogs as MutableSet"
    DogSet ||--o{ Dog : "contains unique"
    
    Person ||--o| ContactMap : "contacts as Map"
    ContactMap ||--o{ Contact : "key-value pairs"
    
    %% Legend/notes
    note "Relationship Types:" as N1
    note "• ||--o{ : To-many (List)" as N2
    note "• ||--o| : To-one (Optional)" as N3
    note "• }o--|| : Inverse (LinkingObjects)" as N4
    note "• ||--|| : Embedded (owned)" as N5
    
    note "Cardinality:" as N6
    note "• | : One and only one" as N7
    note "• || : Zero or one" as N8
    note "• }o : Zero or more" as N9
    note "• { : One or more" as N10
```

#### To-One Relationship

```swift
class Dog: Object {
    @Persisted var owner: Person?   // Optional Object — to-one link
}
```

- Stored as `RLMPropertyTypeObject` with `optional = true`
- Object links must be `Optional` (non-optional Object properties throw at schema discovery)
- Setting to `nil` breaks the link but does **not** delete the target

#### To-Many Relationship (Ordered)

```swift
class Person: Object {
    @Persisted var dogs: List<Dog>  // Ordered to-many
}
```

- Stored with `array = true` on the `RLMProperty`
- `List<T>` where `T: Object` — stored as object links
- `List<T>` where `T` is a primitive — stored as a primitive array column

#### To-Many Relationship (Unordered, Unique)

```swift
class Person: Object {
    @Persisted var tags: MutableSet<Tag>  // Unordered unique
}
```

- Stored with `set = true` on the `RLMProperty`

#### Key-Value Relationship (Dictionary)

```swift
class Person: Object {
    @Persisted var contacts: Map<String, Contact?>  // String-keyed dictionary
}
```

- Stored with `dictionary = true` on the `RLMProperty`
- Object values **must** be optional (`Map<String, Object?>`)
- Key type restricted to `String` (via `_MapKey` protocol)

#### Inverse Relationship (Backlinks)

```swift
class Dog: Object {
    @Persisted(originProperty: "dogs")
    var owners: LinkingObjects<Person>  // Auto-updating backlinks
}
```

- Stored as `RLMPropertyTypeLinkingObjects` — a **computed** property (not a column)
- Requires `originProperty` — the name of the forward-link property on the target type
- Read-only; auto-updates when links change
- Can have **multiple** `LinkingObjects` properties pointing to different origin properties

#### Embedded Objects (Owned)

```swift
class Person: Object {
    @Persisted var address: Address?          // To-one embedded
    @Persisted var previousAddresses: List<Address>  // To-many embedded
}

class Address: EmbeddedObject {
    @Persisted var street: String
    @Persisted var city: String
}
```

- **Cascade delete**: deleting parent deletes all embedded children
- **Single owner**: an embedded object can only have one parent; sharing throws
- **No primary key, no indexing** on embedded objects
- **Nested embedded**: embedded objects can themselves contain embedded objects and `LinkingObjects`

### 3.2 Relationship Constraints (Enforced at Schema Discovery)

| Relationship | Constraint | Where Enforced |
|-------------|-----------|---------------|
| Object link (non-collection) | Must be `Optional` | `Object._rlmPopulateProperty()` — throws "must be marked as optional" |
| `List<Object>` | Must **not** be `Optional` | Throws "must not be marked as optional" |
| `MutableSet<Object>` | Must **not** be `Optional` | Throws "must not be marked as optional" |
| `Map<String, Object>` | Object value **must** be `Optional` | Throws "must be marked as optional" |
| `AnyRealmValue` | Must **not** be `Optional` | `AnyRealmValue._rlmPopulateProperty()` — throws "must not be marked as optional" |
| `LinkingObjects` | Must set `originProperty` | Throws if missing |

---

## 4. Validation Constraints and Defaults

### 4.1 Primary Key Constraints

| Constraint | Detail |
|-----------|--------|
| **Allowed types** | `Int`, `Int8`, `Int16`, `Int32`, `Int64`, `String`, `UUID`, `ObjectId`, `PersistableEnum` (Int/String raw) |
| **Uniqueness** | Enforced by core — duplicate insert throws `RLMException` |
| **Immutability** | Primary key cannot be modified on managed objects; throws on write |
| **Single per class** | Only one `@Persisted(primaryKey: true)` allowed; multiple throw at schema validation |
| **Auto-indexed** | Primary key properties are automatically indexed |
| **Optional primary key** | Supported (`String?`, `Int?`, `ObjectId?`, `UUID?`) but `nil` values are not unique |

### 4.2 Indexing Constraints

The `_Indexable` marker protocol limits which types can be indexed:

| Indexable Types | Not Indexable |
|----------------|---------------|
| `Int`, `Int8`, `Int16`, `Int32`, `Int64` | `Float`, `Double` |
| `Bool` | `Data` |
| `String` | `Decimal128` |
| `Date` | `AnyRealmValue` |
| `UUID` | `Object`, `EmbeddedObject` |
| `ObjectId` | Collections (`List`, `Map`, `MutableSet`) |
| `PersistableEnum` (if raw value is indexable) | `LinkingObjects` |

Indexing improves **equality query** performance but slightly degrades write performance. No other query operations currently use indexes.

### 4.3 Default Value System

Defaults are generated lazily by `_Persistable._rlmDefaultValue()`:

| Type | Default Value | Generated By |
|------|--------------|-------------|
| `Int`, `Int8`, `Int16`, `Int32`, `Int64` | `0` | `_DefaultConstructible` → `init()` |
| `Float`, `Double` | `0.0` | `_DefaultConstructible` |
| `Bool` | `false` | `_DefaultConstructible` |
| `String` | `""` | `_DefaultConstructible` |
| `Data` | `Data()` | `_DefaultConstructible` |
| `Date` | `Date()` (epoch) | `_DefaultConstructible` |
| `Decimal128` | `Decimal128(0)` | `_DefaultConstructible` |
| `ObjectId` | `ObjectId.generate()` | Overrides `_rlmDefaultValue()` — **new random value** |
| `UUID` | `UUID()` | `_DefaultConstructible` — **new random value** |
| `AnyRealmValue` | `.none` | `_DefaultConstructible` |
| `Optional<T>` | `nil` | Overrides `_rlmDefaultValue()` → `.none` |
| `List<T>` | Empty `List()` | `_DefaultConstructible` |
| `Map<K,V>` | Empty `Map()` | `_DefaultConstructible` |
| `MutableSet<T>` | Empty `MutableSet()` | `_DefaultConstructible` |
| `PersistableEnum` | `allCases.first!` | `PersistableEnum._rlmDefaultValue()` |
| `CustomPersistable` | `Self(persistedValue: PersistedType._rlmDefaultValue())` | Delegates to persisted type's default |
| `LinkingObjects` | N/A — requires `originProperty` | `_rlmDefaultValue()` **fatal errors** — must use init |

> **⚠️ Performance note from docs:** Avoid initializing `ObjectId` properties to `ObjectId.generate()` — extra IDs are generated and discarded when reading from Realm. Similarly, avoid `= List()` for collection properties; use `: List<T>` instead.

### 4.4 Schema Discovery & Validation Pipeline

```mermaid
flowchart TD
    Start["Schema Discovery Start"] --> A["ObjectUtil.getSwiftProperties(cls)"]
    
    A --> B{"cls._customRealmProperties()?"}
    B -->|Yes (Macro)| C["Return macro-generated properties<br>→ [RLMProperty]"]
    B -->|No| D{"Any @Persisted properties?"}
    
    D -->|Yes (Modern)| E["getModernProperties(object)"]
    D -->|No (Legacy)| F["getLegacyProperties(object, cls)"]
    
    %% Modern path (@Persisted)
    subgraph ModernPath["Modern @Persisted Path"]
        E --> G["Mirror(reflecting: object).children"]
        G --> H{"child.value is<br>DiscoverablePersistedProperty?"}
        H -->|Yes| I["Create RLMProperty"]
        I --> J["Process Property"]
        J --> K["Strip underscore from name"]
        K --> L["Set type from _rlmType"]
        L --> M["Set optional from _rlmOptional"]
        M --> N["Call _rlmPopulateProperty()"]
        N --> O["Set swiftIvar offset"]
        O --> P["Add to properties array"]
        H -->|No| Q["Skip (non-@Persisted)"]
    end
    
    %% Legacy path (@objc dynamic)
    subgraph LegacyPath["Legacy @objc dynamic Path"]
        F --> R["Mirror children +<br>ObjC runtime introspection"]
        R --> S{"Is @objc dynamic?"}
        S -->|Yes| T["RLMProperty from ObjC metadata<br>(class_getProperty, ivar offsets)"]
        S -->|No| U{"Is RealmSchemaDiscoverable?"}
        U -->|Yes| V["RLMProperty from Swift type"]
        U -->|No| W["Skip (unsupported type)"]
    end
    
    %% Convergence
    ModernPath --> X["Properties array"]
    LegacyPath --> X
    C --> X
    
    X --> Y["Validate property names<br>RLMValidateSwiftPropertyName()"]
    Y --> Z["Detect lazy properties<br>baseName(forLazySwiftProperty:)"]
    Z --> AA["Check type compatibility<br>_RealmSchemaDiscoverable"]
    AA --> AB["Enforce relationship constraints<br>Object._rlmPopulateProperty()"]
    AB --> AC["Final [RLMProperty] array"]
    
    %% Styling
    style ModernPath fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    style LegacyPath fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style Start fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style AC fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
```

**Validation checks performed during schema discovery:**

1. **Property name validation** — `RLMValidateSwiftPropertyName()` rejects invalid names
2. **Lazy property detection** — `baseName(forLazySwiftProperty:)` detects `$__lazy_storage_$_` prefix; throws "Lazy managed property is not allowed"
3. **Ignored properties** — Removed from schema (legacy path only; modern auto-ignores non-`@Persisted`)
4. **Type compatibility** — `_RealmSchemaDiscoverable` conformance checked; throws if unsupported type
5. **Relationship constraints** — Object optionality rules enforced in `Object._rlmPopulateProperty()`
6. **`@Persisted` usage restriction** — `@available(*, unavailable)` on `wrappedValue` prevents use outside `Object`/`EmbeddedObject`

### 4.5 Property Name Mapping

The `propertiesMapping()` override allows mapping public Swift property names to different persisted column names:

```swift
class Person: Object {
    @Persisted var firstName: String
    @Persisted var birthDate: Date
    
    override class func propertiesMapping() -> [String: String] {
        ["firstName": "first_name",    // Swift "firstName" → column "first_name"
         "birthDate": "birth_date"]
    }
}
```

Useful for:
- Syncing with Device Sync JSON schemas that use snake_case
- Renaming properties across migrations without data loss

---

## 5. Comparison: This SDK vs Official Realm vs SwiftData

### 5.1 Schema Definition Comparison

| Feature | This SDK (Realm Swift Community) | Official Realm Swift SDK | Apple SwiftData |
|---------|--------------------------------|-------------------------|-----------------|
| **Model base class** | `Object` / `EmbeddedObject` | `Object` / `EmbeddedObject` | `@Model` macro (no base class) |
| **Property declaration** | `@Persisted var name: Type` | `@Persisted var name: Type` | `var name: Type` (plain) |
| **Legacy property decl** | `@objc dynamic var name: Type` | `@objc dynamic var name: Type` | N/A |
| **Primary key** | `@Persisted(primaryKey: true)` | `@Persisted(primaryKey: true)` | `#Unique` or `@Attribute(.unique)` |
| **Indexing** | `@Persisted(indexed: true)` | `@Persisted(indexed: true)` | `@Attribute(.indexed)` — limited |
| **Default values** | Swift `= value` syntax | Swift `= value` syntax | Swift `= value` or `DefaultValueProvider` |
| **Ignored properties** | Non-`@Persisted` auto-ignored | Non-`@Persisted` auto-ignored | `@Transient` macro |
| **Column name mapping** | `propertiesMapping()` override | `propertiesMapping()` override | `#Column` macro |
| **Schema discovery** | Runtime `Mirror` introspection | Runtime `Mirror` introspection | Compile-time macro expansion |
| **Migration** | Manual `migrationBlock` | Manual `migrationBlock` + Atlas Sync | `VersionedSchema` / `MigrationPlan` |
| **Custom persistable** | `CustomPersistable` / `FailableCustomPersistable` | `CustomPersistable` / `FailableCustomPersistable` | `Codable` conformance / custom transformers |

### 5.2 Type System Comparison

| Type | This SDK | Official Realm | SwiftData |
|------|---------|---------------|-----------|
| `Int` | ✅ | ✅ | ✅ |
| `Int8/16/32/64` | ✅ | ✅ | ❌ (only `Int`) |
| `Float` | ✅ | ✅ | ✅ |
| `Double` | ✅ | ✅ | ✅ |
| `Bool` | ✅ | ✅ | ✅ |
| `String` | ✅ | ✅ | ✅ |
| `Data` | ✅ | ✅ | `Data` (via `Codable`) |
| `Date` | ✅ | ✅ | ✅ |
| `Decimal128` | ✅ | ✅ | ❌ |
| `ObjectId` | ✅ | ✅ | ❌ |
| `UUID` | ✅ | ✅ | ✅ |
| `AnyRealmValue` (Mixed) | ✅ | ✅ | ❌ |
| Enums (`PersistableEnum`) | ✅ RawRepresentable + CaseIterable | ✅ | ✅ (via `Codable`) |
| `List<T>` (ordered) | ✅ | ✅ | `[T]` (native array) |
| `MutableSet<T>` | ✅ | ✅ | ❌ |
| `Map<String, T>` | ✅ | ✅ | `Dictionary` (via `Codable`) |
| `LinkingObjects<T>` | ✅ | ✅ | `@Relationship(inverse:)` |
| `CustomPersistable` | ✅ (any type → persisted type) | ✅ | `ValueProvider` / raw `Codable` |
| Geospatial types | ✅ (`GeoBox`, `GeoCircle`, `GeoPolygon`) | ✅ | ❌ |

### 5.3 Relationship Comparison

| Relationship | This SDK | Official Realm | SwiftData |
|-------------|---------|---------------|-----------|
| **To-one** | `@Persisted var obj: Type?` | `@Persisted var obj: Type?` | `@Relationship var obj: Type?` |
| **To-many (ordered)** | `@Persisted var list: List<Type>` | `@Persisted var list: List<Type>` | `@Relationship var items: [Type]` |
| **To-many (unordered)** | `@Persisted var set: MutableSet<Type>` | `@Persisted var set: MutableSet<Type>` | ❌ |
| **Key-value** | `@Persisted var map: Map<String, Type?>` | `@Persisted var map: Map<String, Type?>` | ❌ |
| **Inverse (backlinks)** | `@Persisted(originProperty:) var links: LinkingObjects<Type>` | Same | `@Relationship(inverse: \Type.prop)` |
| **Embedded/Owned** | `EmbeddedObject` subclass | `EmbeddedObject` subclass | `@Model` with cascade delete rule |
| **Self-referential** | ✅ (Object links to own type) | ✅ | ✅ |
| **Delete rule** | Manual `realm.delete()` / cascade for embedded | Same | `@Relationship(.cascade)` |
| **Many-to-many** | Via `List` on both sides | Same | Via `@Relationship` on both sides |

### 5.4 Validation & Constraints Comparison

| Constraint | This SDK | Official Realm | SwiftData |
|-----------|---------|---------------|-----------|
| **Unique (PK)** | `@Persisted(primaryKey: true)` | Same | `@Attribute(.unique)` |
| **Non-unique PK allowed** | ❌ (throws on dup) | Same | N/A |
| **Indexed** | `@Persisted(indexed: true)` | Same | `@Attribute(.indexed)` |
| **Non-null enforcement** | Non-optional Swift types | Same | Non-optional Swift types |
| **Enum validation** | `PersistableEnum` — non-optional **fatals** on invalid value; optional returns `nil` | Same | Via `Codable` decoding |
| **Type mismatch on write** | Throws `RLMException` | Same | Throws SwiftData error |
| **Schema mismatch** | Migration required or `deleteRealmIfMigrationNeeded` | Same | Lightweight migration automatic; heavy requires `MigrationPlan` |
| **Thread confinement** | Strict: managed objects confined to thread; `ThreadSafeReference` for transport | Same | `@MainActor` by default; `ModelContext` is thread-confined |

### 5.5 Observation & Reactivity Comparison

| Feature | This SDK | Official Realm | SwiftData |
|---------|---------|---------------|-----------|
| **Object observation** | `object.observe { change }` — `ObjectChange<T>` enum | Same | `@Query` + `@Model` auto-updates |
| **Collection observation** | `results.observe { change }` — `RealmCollectionChange<T>` | Same | `@Query` auto-updates |
| **Property-level changes** | ✅ `PropertyChange` with `oldValue`/`newValue` | Same | ❌ (whole-object granularity) |
| **Combine** | `valuePublisher`, `changesetPublisher`, `objectWillChange` | Same | `objectWillChange` via `ObservableObject` |
| **SwiftUI** | `@ObservedResults`, `@ObservedRealmObject`, `@StateRealmObject` | Same | `@Query`, `@Environment(\.modelContext)` |
| **Frozen snapshots** | `freeze()` — immutable, thread-safe copy | Same | ❌ |
| **Key-path filtered observation** | ✅ `observe(keyPaths: [.name, .age])` | Same | Limited |

### 5.6 Key Architectural Differences

| Aspect | This SDK | SwiftData |
|--------|---------|-----------|
| **Schema discovery** | **Runtime** — `Mirror` introspection at first Realm open | **Compile-time** — `@Model` macro generates `Schema` at build |
| **Storage engine** | Custom C++ B+Tree (realm-core) with MVCC | Core Data / SQLite (or in-memory) |
| **File format** | Proprietary `.realm` binary format | SQLite `.sqlite` (or binary store) |
| **Encryption** | AES-256-CBC built-in via `encryptionKey` config | Requires NSFileProtection / encrypting SQLite |
| **Lazy collections** | `Results<T>` — lazily evaluated on access | `@Query` — eagerly fetched on view appear |
| **Transaction model** | Explicit `write { }` blocks | Implicit on `ModelContext.save()` |
| **Concurrency** | MVCC + thread confinement + frozen snapshots | `ModelContext` per thread / actor |

---

## 6. Model Definition Examples (from Test Suite)

### 6.1 Comprehensive All-Types Model

```swift
// From: RealmSwift/Tests/ModernTestObjects.swift
class ModernAllTypesObject: Object {
    @Persisted(primaryKey: true) var pk: ObjectId
    var ignored: Int = 1  // Auto-ignored (not @Persisted)
    
    // Primitives
    @Persisted var boolCol: Bool
    @Persisted var intCol: Int
    @Persisted var int8Col: Int8 = 1
    @Persisted var stringCol: String
    @Persisted var dateCol: Date
    @Persisted var uuidCol: UUID
    @Persisted var decimalCol: Decimal128
    @Persisted var anyCol: AnyRealmValue
    @Persisted var intEnumCol: ModernIntEnum
    
    // Optionals
    @Persisted var optIntCol: Int?
    @Persisted var optStringCol: String?
    @Persisted var optDateCol: Date?
    
    // Relationships
    @Persisted var objectCol: ModernAllTypesObject?      // Self-referential to-one
    @Persisted var arrayCol: List<ModernAllTypesObject>   // To-many ordered
    @Persisted var setCol: MutableSet<ModernAllTypesObject> // To-many unordered
    @Persisted var mapCol: Map<String, ModernAllTypesObject?> // Keyed
    
    // Primitive collections
    @Persisted var arrayBool: List<Bool>
    @Persisted var setInt: MutableSet<Int>
    @Persisted var mapString: Map<String, String>
    
    // Backlinks
    @Persisted(originProperty: "objectCol")
    var linkingObjects: LinkingObjects<ModernAllTypesObject>
}
```

### 6.2 Embedded Object Hierarchy

```swift
// Parent → Embedded Level 1 → Embedded Level 2 → Embedded Level 3
class ModernEmbeddedParentObject: Object {
    @Persisted var object: ModernEmbeddedTreeObject1?     // Single embedded
    @Persisted var array: List<ModernEmbeddedTreeObject1> // Array of embedded
}

class ModernEmbeddedTreeObject1: EmbeddedObject {
    @Persisted var value = 0
    @Persisted var bool = false
    @Persisted var child: ModernEmbeddedTreeObject2?      // Nested embedded
    @Persisted var children: List<ModernEmbeddedTreeObject2>
    
    @Persisted(originProperty: "object") var parent1: LinkingObjects<ModernEmbeddedParentObject>
    @Persisted(originProperty: "array")  var parent2: LinkingObjects<ModernEmbeddedParentObject>
}

class ModernEmbeddedTreeObject2: EmbeddedObject {
    @Persisted var value = 0
    @Persisted var child: ModernEmbeddedTreeObject3?
    @Persisted var children: List<ModernEmbeddedTreeObject3>
    
    @Persisted(originProperty: "child")   var parent3: LinkingObjects<ModernEmbeddedTreeObject1>
    @Persisted(originProperty: "children") var parent4: LinkingObjects<ModernEmbeddedTreeObject1>
}

class ModernEmbeddedTreeObject3: EmbeddedObject {
    @Persisted var value = 0
    
    @Persisted(originProperty: "child")   var parent3: LinkingObjects<ModernEmbeddedTreeObject2>
    @Persisted(originProperty: "children") var parent4: LinkingObjects<ModernEmbeddedTreeObject2>
}
```

### 6.3 Enum Properties

```swift
enum ModernIntEnum: Int, Codable, PersistableEnum {
    case first = 1
    case second = 2
    case third = 7
}

enum ModernStringEnum: String, Codable, PersistableEnum {
    case first = "a"
    case second = "b"
    case third = "g"
}

class ModernCollectionsOfEnums: Object {
    @Persisted var listInt: List<EnumInt>
    @Persisted var setInt: MutableSet<EnumInt>
    @Persisted var mapString: Map<String, EnumString>
    @Persisted var listIntOpt: List<EnumInt?>        // Optional enum in list
    @Persisted var mapStringOpt: Map<String, EnumString?>
}
```

### 6.4 CustomPersistable with EmbeddedObject Mapping

```swift
struct EmbeddedObjectWrapper: CustomPersistable {
    typealias PersistedType = ModernEmbeddedObject
    init(persistedValue: ModernEmbeddedObject) {
        self.value = persistedValue.value
    }
    var persistableValue: ModernEmbeddedObject {
        ModernEmbeddedObject(value: [value])
    }
    var value: Int
}

class AllCustomPersistableTypes: Object {
    @Persisted var bool: BoolWrapper
    @Persisted var int: IntWrapper
    @Persisted var string: StringWrapper
    @Persisted var object: EmbeddedObjectWrapper       // Maps to embedded object
    @Persisted var optObject: EmbeddedObjectWrapper?   // Optional embedded mapping
}
```

### 6.5 Primary Key Variants

```swift
class ModernPrimaryStringObject: Object {
    @Persisted(primaryKey: true) var pk: String
}
class ModernPrimaryIntObject: Object {
    @Persisted(primaryKey: true) var pk: Int
}
class ModernPrimaryUUIDObject: Object {
    @Persisted(primaryKey: true) var pk: UUID
}
class ModernPrimaryObjectIdObject: Object {
    @Persisted(primaryKey: true) var pk: ObjectId
}
class ModernPrimaryOptionalStringObject: Object {
    @Persisted(primaryKey: true) var pk: String?    // Optional PK allowed
}
class ModernPrimaryIntEnumObject: Object {
    @Persisted(primaryKey: true) var pk: ModernIntEnum  // Enum PK
}
```

---

## 7. Summary of Differences vs Official Realm

This project **is** the official Realm Swift SDK (open-source community edition). There are no custom differences in the schema/model system — it uses the same `@Persisted` property wrapper, the same type system, and the same ObjC++ bridge to realm-core.

The meaningful comparison is **Realm vs SwiftData**:

| Dimension | Realm (this project) | SwiftData |
|-----------|---------------------|-----------|
| Schema approach | Runtime reflection (Mirror) | Compile-time macros |
| Storage | Custom C++ B+Tree (realm-core) | SQLite (Core Data) |
| Migration | Manual block | Lightweight auto + manual plan |
| Concurrency | MVCC + thread confinement + frozen | MainActor + ModelContext |
| Collection types | `List`, `MutableSet`, `Map`, `AnyRealmValue` | Native `[T]`, `Dictionary` |
| Observation | Fine-grained (property-level) | Coarse (object-level) |
| Encryption | Built-in AES-256 | External (file-level) |
| Geospatial | ✅ Native | ❌ |
| Sync | Atlas Device Sync (not in this repo) | CloudKit (separate) |

---

*Generated as part of the Realm Swift Community project analysis.*
