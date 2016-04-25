##Overview
`SQLiteQueryable` exposes an interface for building queries for the model.

####Query
A base query for the model.    
`select * from <table_ame>`
```swift
static var query: QueryType {get}
```

***

```swift
public protocol SQLiteQueryable {
    static var query: QueryType {get}
}
```
