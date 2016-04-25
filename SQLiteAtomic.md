##Overview
`SQLiteAtomic` exposes an interface for performing atomic transactions on the cache and database.

####Transaction
Synchronous block of code that guarantees all other access to the database and cache to be locked. 
```swift
static func transaction(execute: Void -> Void)
```

***

```swift
public protocol SQLiteAtomic {
    static func transaction(execute: Void -> Void)
}
```