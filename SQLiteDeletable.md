##Overview
`SQLiteDeletable` exposes an interface for deleting rows from the database associated with the model.

####Delete All
Deletes all rows in the table associated with the model.       
Executes on current thread and on background thread respectively.
```swift
static func deleteAll() throws -> Void
static func deleteAllInBackground(completion: Completion?) -> Void
```

####Delete
Deletes rows that satisfy the query in the table associated with the model.       
Executes on current thread and on background thread respectively.
```swift
static func delete(query: QueryType) throws -> Void
static func deleteInBackground(query: QueryType, completion: Completion?) -> Void
```

***

```swift
public protocol SQLiteDeletable {
    static func deleteAll() throws -> Void
    static func deleteAllInBackground(completion: Completion?) -> Void
    
    static func delete(query: QueryType) throws -> Void
    static func deleteInBackground(query: QueryType, completion: Completion?) -> Void
}
```