##Overview
`SQLiteGettable` facilitates the transfer of data from the model layer to the database and cache layer.

##Setters

####Basic Value Setters
Sets a value to the cache layer. Will be written to the database if the instance is saved. O(1) time.
```swift
func set<V: Value>(column: Expression<V>, value: V)
func set<V: Value>(column: Expression<V?>, value: V?)
```

####Relationship Setters
Sets relationship. Executed on current thread. Automatically saved to the database.
```swift
func set<V: SQLiteModel>(column: Relationship<V>, value: V)
func set<V: SQLiteModel>(column: Relationship<V?>, value: V?)
func set<V: SQLiteModel>(column: Relationship<[V]>, value: [V])
```

####Background Relationship Setters
Sets relationship. Executed on background thread. Automatically saved to the database.
```swift
func setInBackground<V: SQLiteModel>(column: Relationship<V>, value: V, completion: (Void -> Void)?)
func setInBackground<V: SQLiteModel>(column: Relationship<V?>, value: V?, completion: (Void -> Void)?)
func setInBackground<V: SQLiteModel>(column: Relationship<[V]>, value: [V], completion: (Void -> Void)?)
```

***

```swift
public protocol SQLiteSettable {
    func set<V: Value>(column: Expression<V>, value: V)
    func set<V: Value>(column: Expression<V?>, value: V?)
    
    func set<V: SQLiteModel>(column: Relationship<V>, value: V)
    func set<V: SQLiteModel>(column: Relationship<V?>, value: V?)
    func set<V: SQLiteModel>(column: Relationship<[V]>, value: [V])
    
    func setInBackground<V: SQLiteModel>(column: Relationship<V>, value: V, completion: (Void -> Void)?)
    func setInBackground<V: SQLiteModel>(column: Relationship<V?>, value: V?, completion: (Void -> Void)?)
    func setInBackground<V: SQLiteModel>(column: Relationship<[V]>, value: [V], completion: (Void -> Void)?)
}
```