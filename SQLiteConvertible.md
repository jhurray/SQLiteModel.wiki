##Overview

`SQLiteConvertible` allows customization for the setup of a database in relation to a model.

##Table
Name of the table in the database. 
Override for custom table name.
Can be used for creating custom queries. 
```swift
static var tableName : String {get}
```

##Connection
An optional override to supply a database connection for the table.
Defaults to a shared database connection supplied by the framework that connects to a database on Disk.
```swift
static var connection: Database {get}
```

***

```swift
public protocol SQLiteConvertible: SQLiteModelAbstract {
    static var tableName: String {get}
    static var connection: Database {get}
}
```