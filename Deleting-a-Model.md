Models conforming to SQLiteModel can be deleted both statically and as instances. 

####Static
All models conforming to SQLiteModel have the static methods `delete` and `deleteAll`. 

The following is an example of how to delete every Movie in your database.
```swift
try Movie.deleteAll()
```

`delete` has a `Query` parameter, so you can delete specific rows.     
The following is an example of how to delete movies that made under 1000 dollars of gross.
```swift
let query = Movie.query.filter(Movie.Gross < 1000)
try Movie.delete(query)
```

>`Query` is a type declared in `SQLite.swift`. More info can be found [here](https://github.com/stephencelis/SQLite.swift/blob/master/Documentation/Index.md#building-complex-queries)

###Instance 

All instances of model types conforming to SQLiteModel have the `delete` method.

Calling delete will remove the row associated with the instance from the table associated with the model, and also clear the cache of any data associated with the instance.

```swift
// Probably a good choice to delete :)
let id = indianaJonesAndTheCrystalSkull.localID
try indianaJonesAndTheCrystalSkull.delete()

let shouldBeNil: Movie? = try Movie.find(id) // nil
```

###Relationships

Relationships will cascade on delete, so its probably a good idea to keep singular relationships as optionals if those values may be deleted.

```swift
let aNewHope = empireStrikesBack => Movie.Prequel
try aNewHope.delete()
let shouldBeNil: Movie? = empireStrikesBack => Movie.Prequel // nil
```
