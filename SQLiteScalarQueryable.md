##Overview
`SQLiteScalarQueryable` exposes an interface for scalar (aggregate) queries.

####Count
Returns the number of rows in the table associated with the model.     
Executes on current thread and on background thread respectively.
```swift
static func count() throws -> Int
static func countInBackground(completion: (Int, SQLiteModelError?) -> Void)
```

***

```swift
public protocol SQLiteScalarQueryable {
    static func count() throws -> Int
    static func countInBackground(completion: (Int, SQLiteModelError?) -> Void)
}
```
