Currently the only scalar query supported is `count`. This is a quicker operation than fetching all instances of a model and getting the count of the array.

```swift
let count = try Movie.count()
```

In the future I would like to support a larger suite of aggregate functions like min, max, sum, and average.

> `SQLite.swift` supports a variety of scalar queries. More information can be found [here](https://github.com/stephencelis/SQLite.swift/blob/master/Documentation/Index.md#aggregation)