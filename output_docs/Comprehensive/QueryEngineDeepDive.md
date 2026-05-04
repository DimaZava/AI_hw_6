# Query Engine Deep Dive

This document traces the implementation of Realm's query engine from public API methods (`filter()`, `where()`) through predicate parsing, AST generation, execution, and performance optimizations. It also highlights thread‑safety considerations.

## 1. Public Query API

### Swift API
- `Results.filter(_:)` – accepts an `NSPredicate` or a format string.
- `List.filter(_:)`, `LinkingObjects.filter(_:)`, `Map.filter(_:)` – same semantics.
- `where` clause (Swift‑only) – a type‑safe predicate builder (not covered here; internally converts to `NSPredicate`).

### Objective‑C API
- `-[RLMCollection objectsWhere:]` and `-[RLMCollection objectsWithPredicate:]`.
- `+[RLMObject objectsWhere:]` / `+[RLMObject objectsWithPredicate:]` for class‑level queries.

**Entry point**: All Swift/ObjC calls eventually land on `-[RLMCollection objectsWithPredicate:]` (or its managed counterpart).

## 2. Predicate Parsing

### From NSPredicate to Realm Query
The conversion is performed by `RLMPredicateToQuery()` (defined in `RLMQueryUtil.mm`). It takes:
- `NSPredicate *predicate`
- `RLMObjectSchema *objectSchema`
- `RLMSchema *schema`
- `Group &group` (the underlying Realm core group)

**Steps**:
1. Create a base Query on the object’s table: `get_table(group, objectSchema).where()`.
2. Instantiate a `QueryBuilder` with the query, group, and schema.
3. Call `QueryBuilder::apply_predicate(predicate, objectSchema)`.

### QueryBuilder::apply_predicate
This method recursively walks the predicate tree:

- **NSCompoundPredicate** (AND/OR/NOT):
  - AND: groups subpredicates with `m_query.group()` / `m_query.end_group()`.
  - OR: uses `process_or_group` helper to combine subpredicates with `m_query.or()`.
  - NOT: wraps the subpredicate with `m_query.Not()`.

- **NSComparisonPredicate**:
  - Determines expression types (key‑path vs. constant vs. function).
  - Dispatches to appropriate handler:
    - `apply_column_expression` – both sides are key‑paths.
    - `apply_value_expression` – key‑path vs. constant value.
    - `apply_function_expression` – for `SUBQUERY(…).@count` patterns.
    - `apply_map_expression` – for dictionary subscript queries.

- **Special operators**:
  - `NSBetweenPredicateOperatorType` and `NSInPredicateOperatorType` are rewritten into equivalent comparison chains.
  - `NSAnyPredicateModifier` is supported for collection operators (`ANY`, `SOME`, `ALL`).

### Predicate Parsing Flow

```mermaid
flowchart TD
    Start["NSPredicate"] --> Type{"Predicate Type?"}
    
    Type -->|NSCompoundPredicate| Compound["Compound (AND/OR/NOT)"]
    Compound --> AND["AND predicate"]
    Compound --> OR["OR predicate"]
    Compound --> NOT["NOT predicate"]
    
    Type -->|NSComparisonPredicate| Comparison["Comparison"]
    Comparison --> ExprType{"Expression Types?"}
    
    ExprType -->|Key‑path vs Constant| ValueExpr["apply_value_expression()"]
    ExprType -->|Key‑path vs Key‑path| ColumnExpr["apply_column_expression()"]
    ExprType -->|Function| FunctionExpr["apply_function_expression()"]
    ExprType -->|Dictionary| MapExpr["apply_map_expression()"]
    
    ValueExpr --> OpType{"Operator Type?"}
    OpType -->|==, !=, <, >, <=, >=| Numeric["add_numeric_constraint()"]
    OpType -->|BEGINSWITH, CONTAINS, ENDSWITH| String["add_string_constraint()"]
    OpType -->|BETWEEN, IN| Rewrite["Rewrite to chain<br>of comparisons"]
    
    %% Special handling
    Comparison --> AnyMod{"ANY/SOME/ALL modifier?"}
    AnyMod -->|YES| CollectionOp["Collection operator<br>Process each element"]
    AnyMod -->|NO| Direct["Direct comparison"]
    
    %% Key‑path resolution
    ValueExpr --> KeyPath["key_path_from_string()"]
    ColumnExpr --> KeyPath
    KeyPath --> Split["Split by '.'"]
    Split --> Resolve["Resolve each segment<br>to RLMProperty"]
    Resolve --> ColumnRef["ColumnReference<br>with link chain"]
    
    %% Query building
    Numeric --> AddConstraint["m_query.add_constraint()"]
    String --> AddConstraint
    Direct --> AddConstraint
    CollectionOp --> AddConstraint
    
    AddConstraint --> QueryObj["Query object<br>with expression tree"]
    
    %% Styling
    style Start fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style Compound fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style Comparison fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style ValueExpr fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    style KeyPath fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style QueryObj fill:#fce4ec,stroke:#c2185b,stroke-width:2px
```

### Key‑Path Resolution
Key‑paths are parsed by `key_path_from_string()` which splits the dot‑separated path and resolves each segment to a `RLMProperty`. The result is a `KeyPath` object that holds a chain of column references and link information.

## 3. AST and Execution Path

### Internal Representation
Realm Core uses a **query expression tree** built from template classes (`Columns<T>`, `Subexpr`, `Expression`). The `QueryBuilder` translates each predicate into a series of `add_constraint()` calls that append nodes to the tree.

Example: `age >= 21` becomes:
```cpp
m_query.add_constraint<Columns<Int>>(column_ref, >=, 21);
```

### Query Execution
- The `Query` object is a lightweight description of the filter conditions; it does not scan data until needed.
- When results are first accessed (e.g., iteration, count, snapshot), the query is **evaluated**:
  1. The query engine creates a `TableView` that contains the matching rows.
  2. The `TableView` can be **lazy** (only fetches rows as requested) or **snapshot** (fixed at a version).
  3. Evaluation uses Realm Core’s **query engine** which can employ indexes, vectorized scanning, and late materialization.

### Query Execution Path

```mermaid
sequenceDiagram
    participant App as 📱 Application
    participant Results as Results/RLMResults
    participant Query as Query Object
    participant TableView as TableView
    participant Core as Realm Core
    participant Storage as 💾 Storage
    
    App->>Results: Access (count, first, forEach)
    
    alt First access (lazy evaluation)
        Results->>Query: evaluate()
        Query->>Core: Query::find_all()
        Core->>Core: Check indexes
        alt Index available
            Core->>Core: Use B‑Tree index seek
        else No index
            Core->>Core: Full table scan<br>Vectorized evaluation
        end
        Core->>TableView: Create TableView
        TableView->>Storage: Fetch first batch (16 rows)
        Storage-->>TableView: Row data
        TableView-->>Query: TableView handle
        Query-->>Results: Evaluation complete
    else Subsequent access
        Results->>TableView: Get next batch
        TableView->>Storage: Fetch more rows
        Storage-->>TableView: Row data
        TableView-->>Results: Return data
    end
    
    Results-->>App: Return results
    
    Note over Results,Storage: Live vs Snapshot Mode
    alt Live mode (auto‑refresh)
        Results->>Results: Register for notifications
        Core->>Results: Notify on commit
        Results->>Query: Re‑evaluate if needed
    else Snapshot mode
        Results->>TableView: Freeze at version
        TableView->>TableView: Copy rows
    end
    
    Note over App,Storage: Performance Optimizations
    Core->>Core: Late materialization<br>(defer column reads)
    Core->>Core: Predicate pushdown<br>(filter at storage level)
    Core->>Core: Batch fetching<br>(16‑row buffer)
```

### AST → Executor Flow
```
NSPredicate
    ↓
RLMPredicateToQuery
    ↓
QueryBuilder::apply_predicate
    ↓
add_constraint / add_numeric_constraint / add_string_constraint …
    ↓
Query::add_expression (core)
    ↓
Query::find_all (core) → TableView
    ↓
Results wrapper (auto‑updating)
```

### Query Engine Flow Diagram

```mermaid
flowchart TD
    subgraph API["📱 Public API Layer"]
        A["Swift: results.filter(predicate)"]
        B["Swift: results.where { $0.age > 21 }"]
        C["ObjC: [collection objectsWithPredicate:]"]
    end
    
    subgraph PREDICATE["🔤 Predicate Parsing"]
        D["NSPredicate creation"]
        E["RLMPredicateToQuery()<br><i>RLMQueryUtil.mm</i>"]
        F["QueryBuilder::apply_predicate()"]
    end
    
    subgraph AST["🌳 AST Construction"]
        G["Key‑path resolution<br>key_path_from_string()"]
        H["Expression type detection"]
        I["Constraint addition<br>add_numeric_constraint()<br>add_string_constraint()"]
    end
    
    subgraph QUERY["⚙️ Query Object"]
        J["Query object (core)"]
        K["Expression tree<br>Columns<T>, Subexpr, Expression"]
        L["Index selection<br>if property indexed"]
    end
    
    subgraph EXECUTION["🚀 Execution"]
        M["Query::find_all()"]
        N["TableView creation<br>Lazy/snapshot mode"]
        O["B+Tree traversal<br>Vectorized scanning"]
    end
    
    subgraph RESULTS["📊 Results"]
        P["RLMResults wrapper"]
        Q["Auto‑updating (live)"]
        R["Thread‑confined"]
    end
    
    subgraph STORAGE["💾 Storage"]
        S[(".realm file<br>Memory‑mapped B+Tree")]
    end
    
    %% Connections
    A --> D
    B --> D
    C --> D
    D --> E --> F
    F --> G --> H --> I --> J
    J --> K --> L --> M
    M --> N --> O --> P
    P --> Q --> R
    O -.-> S
    
    %% Styling
    style API fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style PREDICATE fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style AST fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style QUERY fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    style EXECUTION fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style RESULTS fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style STORAGE fill:#e0f2f1,stroke:#00695c,stroke-width:2px
```

## 4. Performance Optimizations

### Indexes
- Properties marked `indexed:YES` (or via `+[RLMObject indexedProperties]`) have a **search index** in the underlying table.
- The query engine automatically uses indexes for:
  - Equality comparisons (`property == value`).
  - Range queries on ordered types (integers, dates) when the index is ordered.
  - String prefix/suffix queries (with limitations).
- Indexes are maintained automatically on writes.

### Lazy Evaluation
- `Results` objects do not evaluate the query until the first access (e.g., `count`, `first`, `forEach`).
- Iteration uses a **fast enumeration** buffer that fetches rows in batches (size = `RLMEnumerationBufferSize` = 16).
- `TableView` can be **live** (auto‑updates with writes) or **snapshot** (fixed at transaction version). Snapshot is used inside write transactions.

### Caching
- **Query reuse**: The same `Results` object can be filtered/sorted again; the underlying `Query` is cloned and refined.
- **Metadata caching**: Schema and property‑to‑column mappings are cached per `RLMRealm` instance.
- **Predicate transformation**: No caching of parsed predicates; each `filter()` call re‑parses the `NSPredicate`.

### Collection Operators
Operators like `@count`, `@min`, `@max`, `@sum`, `@avg` are evaluated **eagerly** but use optimized core methods that avoid materializing all objects.

Example: `list.@count >= 5` is transformed into a `size` constraint on the link list, not a separate count of objects.

### Subqueries
`SUBQUERY(collection, variable, predicate).@count` is supported with limitations:
- The subquery predicate is recursively converted to a `Query`.
- The outer query compares the subquery’s count with a numeric constant.
- The subquery is evaluated **once per outer object** (correlated subquery). Performance depends on indexing of the inner collection.

## 5. Thread‑Safety Issues

### Realm Thread Confinement
- Queries are **bound to the thread** on which the `RLMRealm` was opened.
- `Results` cannot be passed across threads directly; use `ThreadSafeReference`.
- `RLMThreadSafeReference` captures the underlying `realm::Results` (or `realm::Object`) and can be resolved on another thread’s Realm.

### Query Evaluation and Versioning
- A `Results` object reflects the **transaction version** at the time of its creation (or the last explicit `refresh`).
- If the Realm is in **auto‑refresh mode** (default on main thread), the `Results` are **live** and update automatically after each commit.
- On threads without a runloop (e.g., background queues), you must call `-[RLMRealm refresh]` to see changes.

### Write Transactions
- Querying inside a write transaction sees all uncommitted changes.
- The query engine uses the **current transaction’s snapshot**; no locking or blocking of other threads.
- Concurrent writes on other threads do not affect the query until the Realm is refreshed.

### Thread Safety & Versioning Diagram

```mermaid
flowchart TD
    subgraph THREAD1["🧵 Thread 1 (Main Thread)"]
        A1["Realm A (version 5)"]
        B1["Results X<br>Created at version 5"]
        C1["Auto‑refresh enabled"]
    end
    
    subgraph THREAD2["🧵 Thread 2 (Background)"]
        A2["Realm B (version 5)"]
        B2["Results Y<br>Created at version 5"]
        C2["Manual refresh required"]
    end
    
    subgraph STORAGE["💾 Shared Storage"]
        D["Realm file<br>Version history"]
        E["Version 5: Initial state"]
        F["Version 6: Thread 1 write"]
        G["Version 7: Thread 2 write"]
    end
    
    %% Thread 1 operations
    A1 --> H["Write transaction"]
    H --> I["Commit → version 6"]
    I --> J["Auto‑refresh"]
    J --> B1["Results X updates<br>to version 6"]
    
    %% Thread 2 operations
    A2 --> K["Write transaction"]
    K --> L["Commit → version 7"]
    L --> M["Manual refresh() needed"]
    M --> N["A2.refresh()"]
    N --> B2["Results Y updates<br>to version 7"]
    
    %% Cross‑thread issues
    B1 --> O["❌ Cannot pass to Thread 2"]
    O --> P["Use ThreadSafeReference"]
    P --> Q["ThreadSafeReference<br>captures version + object key"]
    Q --> R["Resolve on Thread 2's Realm"]
    R --> S["✅ Accessible on Thread 2"]
    
    %% Versioning
    E --> F
    F --> G
    
    %% Styling
    style THREAD1 fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style THREAD2 fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style STORAGE fill:#e0f2f1,stroke:#00695c,stroke-width:2px
    
    note "Key Concepts:" as NOTE1
    note "• Each thread has its own Realm instance" as NOTE2
    note "• Results are bound to Realm version" as NOTE3
    note "• Main thread auto‑refreshes on runloop" as NOTE4
    note "• Background threads need manual refresh" as NOTE5
    note "• ThreadSafeReference enables cross‑thread access" as NOTE6
```

### Pitfalls
1. **Stale Results**: Holding a `Results` object across a write transaction without refreshing may return outdated rows.
2. **Invalidation**: If the source collection is deleted (e.g., parent object deleted), the `Results` become invalid and throw exceptions on access.
3. **Index Stability**: Indexes are updated synchronously during writes; queries inside a write transaction see the updated indexes immediately.

## 6. Code Flow Annotated Snippets

### Predicate to Query Conversion (simplified)
```objc
// RLMResults.mm
- (RLMResults *)objectsWithPredicate:(NSPredicate *)predicate {
    return translateErrors([&] {
        auto query = RLMPredicateToQuery(predicate, _info->rlmObjectSchema, _realm.schema, _realm.group);
        return [self subresultsWithResults:_results.filter(std::move(query))];
    });
}
```

### Key‑Path to ColumnReference
```objc
ColumnReference QueryBuilder::column_reference_from_key_path(KeyPath&& kp, bool isAggregate) {
    // Walks the property chain, resolving each link column.
    // Returns a ColumnReference that holds a core::Column<type> and property metadata.
}
```

### Adding a Numeric Constraint
```cpp
template <typename A, typename B>
void QueryBuilder::add_numeric_constraint(RLMPropertyType datatype,
                                          NSPredicateOperatorType operatorType,
                                          A&& lhs, B&& rhs) {
    switch (datatype) {
        case RLMPropertyTypeInt:
            m_query.add_constraint<Columns<Int>>(std::move(lhs), operatorType, std::move(rhs));
            break;
        // … handles Float, Double, Decimal128, Date
    }
}
```

### Subquery Handling
```objc
void QueryBuilder::apply_function_expression(RLMObjectSchema *objectSchema,
                                             NSExpression *functionExpression,
                                             NSPredicateOperatorType operatorType,
                                             NSExpression *right) {
    // Expects SUBQUERY(collection, variable, predicate).@count
    NSPredicate *subqueryPredicate = …;
    Query subquery = RLMPredicateToQuery(subqueryPredicate, …);
    add_numeric_constraint(RLMPropertyTypeInt, operatorType,
                           collectionColumn.resolve<Link>(std::move(subquery)).count(),
                           value);
}
```

## 7. Recommendations for Developers

- **Use indexed properties** for frequently queried fields (equality / range).
- **Prefer `filter` with parameterized predicates** over string formatting to avoid parsing overhead.
- **Chain queries** rather than creating separate `Results` objects; the engine can merge constraints.
- **Be mindful of thread confinement** – never pass `Results` across threads without a `ThreadSafeReference`.
- **Refresh Realms on background threads** before evaluating queries to get the latest data.
- **Avoid expensive subqueries** on large collections; consider denormalizing counts.

## 8. Future Improvements

- **Predicate caching**: Could cache parsed `NSPredicate` → `Query` mappings for repeated use.
- **More Swift‑native predicates**: The `where` clause could generate more efficient core queries.
- **Parallel query evaluation**: Realm Core could exploit multiple cores for scanning large tables.

---

*Generated from analysis of Realm Swift community edition (commit: latest).*