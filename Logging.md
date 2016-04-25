SQLiteModel supports verbose logging of errors and SQL transactions. The class that controls logging is the `SQLiteModelLogManager`.

To start logging call: 

```swift
SQLiteModelLogManager.startLogging()
```

To stop logging call: 

```swift
SQLiteModelLogManager.stopLogging()
```
