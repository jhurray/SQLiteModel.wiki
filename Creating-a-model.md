All models conforming to `SQLiteModel` have a static method called `new` which will create a new instance of that model and insert it into the database. Notice we don't have to set the `Gross` because it has a default value of 0.

```swift
let theRoom = try Movie.new([
        Movie.Title <- "The Room",
        Movie.ReleaseDate <- NSDate(timeIntervalSince1970: 144000)
    ])
```

> The `<-` operator is declared in `SQLite.swift` and is used to create `Setter`s which map values to columns. More info on setters can be found [here](https://github.com/stephencelis/SQLite.swift/blob/master/Documentation/Index.md#setters) 