##Overview
`SQLiteCreatable` exposes an interface for inserting rows into the table associated with the model.

####New
Inserts a new row into the database associated with the model and updates the cache.    
Executes on current thread and on background thread respectively.
```swift
static func new(setters: [Setter], relationshipSetters: [RelationshipSetter]) throws -> Self
static func newInBackground(setters: [Setter], relationshipSetters: [RelationshipSetter], completion: ((Self?, SQLiteModelError?) -> Void)?)
```

***

```swift
public protocol SQLiteCreatable {
    static func new(setters: [Setter], relationshipSetters: [RelationshipSetter]) throws -> Self
    static func newInBackground(setters: [Setter], relationshipSetters: [RelationshipSetter], completion: ((Self?, SQLiteModelError?) -> Void)?)
}
```