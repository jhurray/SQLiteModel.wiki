##Overview

`SQLiteConvertible` facilitates the transfer of data from the model layer to the data / cache layer and vice versa. 

##Table
Name of the table in the database. 
Override for custom table name.
Can be used for creating custom queries. 
```swift
static var tableName : String {get}
```

##Getters

####Basic Value Getters
Returns a value that can be stored in a database. O(1) time.
```swift
func get<V: Value>(column: Expression<V>) -> V
func get<V: Value>(column: Expression<V?>) -> V?
```

####Relationship Getters
Returns SQLiteModel(s). Executed on current thread.
```swift
func get<V: SQLiteModel>(column: Relationship<V>) -> V
func get<V: SQLiteModel>(column: Relationship<V?>) -> V?
// Ordered by localID Ascending
func get<V: SQLiteModel>(column: Relationship<[V]>) -> [V]
```
####Background Relationship Getters
Returns SQLiteModel(s). Executed on background thread.
```swift
func getInBackground<V: SQLiteModel>(column: Relationship<V>, completion: (V) -> Void)
func getInBackground<V: SQLiteModel>(column: Relationship<V?>, completion: (V?) -> Void)
// Ordered by localID Ascending
func getInBackground<V: SQLiteModel>(column: Relationship<[V]>, completion: ([V]) -> Void)
```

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
public protocol SQLiteConvertible: SQLiteModelAbstract {
    
    func get<V: Value>(column: Expression<V>) -> V
    func get<V: Value>(column: Expression<V?>) -> V?
    
    func get<V: SQLiteModel>(column: Relationship<V>) -> V
    func get<V: SQLiteModel>(column: Relationship<V?>) -> V?
    // Ordered by localID Ascending
    func get<V: SQLiteModel>(column: Relationship<[V]>) -> [V]
    
    func getInBackground<V: SQLiteModel>(column: Relationship<V>, completion: (V) -> Void)
    func getInBackground<V: SQLiteModel>(column: Relationship<V?>, completion: (V?) -> Void)
    // Ordered by localID Ascending
    func getInBackground<V: SQLiteModel>(column: Relationship<[V]>, completion: ([V]) -> Void)
    
    func set<V: Value>(column: Expression<V>, value: V)
    func set<V: Value>(column: Expression<V?>, value: V?)
    
    func set<V: SQLiteModel>(column: Relationship<V>, value: V)
    func set<V: SQLiteModel>(column: Relationship<V?>, value: V?)
    func set<V: SQLiteModel>(column: Relationship<[V]>, value: [V])
    
    func setInBackground<V: SQLiteModel>(column: Relationship<V>, value: V, completion: (Void -> Void)?)
    func setInBackground<V: SQLiteModel>(column: Relationship<V?>, value: V?, completion: (Void -> Void)?)
    func setInBackground<V: SQLiteModel>(column: Relationship<[V]>, value: [V], completion: (Void -> Void)?)
    
    static var tableName : String {get}
}
```