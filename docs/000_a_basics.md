## The basics

### Variables

``` swift
let dummyTrue = true
let dummyFalse = false

let dummyConstant = 4
var dummyVariable = 7
var x = 0.0, y = 0.0, z = 0.0

// Type annotation
var welcomeMessage: String
var red, green, blue: Double //64
var red, green, blue: Float //32

```
### String interpolation
``` swift
let dummyConstant = 4
print(dummyConstant)
print("dummyConstant is \(dummyConstant)")
```

### Tuple
``` swift
let http404Error = (404, "Not Found")
print("The status code is \(http404Error.0)")
print("The status message is \(http404Error.1)")

// decompose
let (justTheStatusCode, _) = http404Error
let (statusCode, statusMessage) = http404Error

print("The status code is \(statusCode)")

// named tuple
let http200Status = (statusCode: 200, description: "OK")
print("The status code is \(http200Status.statusCode)")
print("The status message is \(http200Status.description)")
```

### Optional (nullable)
``` swift
var serverResponseCode: Int? = 404
// serverResponseCode contains an actual Int value of 404
serverResponseCode = nil
// serverResponseCode now contains no value

var surveyAnswer: String?
// surveyAnswer is automatically set to nil
```

### Range Operators
``` swift
for index in 1...5 {
    print("\(index)")
}

let names = ["Anna", "Alex", "Brian", "Jack"]
let count = names.count
for i in 0..<count {
    print("Person \(i + 1) is called \(names[i])")
}
// Person 1 is called Anna
// Person 2 is called Alex
// Person 3 is called Brian
// Person 4 is called Jack

for name in names[2...] {
    print(name)
}
// Brian
// Jack

for name in names[...2] {
    print(name)
}
// Anna
// Alex
// Brian

for name in names[..<2] {
    print(name)
}
// Anna
// Alex
```

### Dummy
``` swift

```