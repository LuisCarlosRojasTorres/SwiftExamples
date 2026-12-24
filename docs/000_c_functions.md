## Functions


### Basic

``` swift
func DummyFunction(dummyLabel1 dummyArgument1: DummyType1) -> DummyType2 {
    var ans : DummyType2
    return ans
}

// No arguments, but Return
func sayHelloWorld() -> String {
    return "hello, world"
}
print(sayHelloWorld())

// Many arguments
func sumOfIntegers(a: Int, b: Int) -> Int{
    return a + b
}

// No return, but arguments
func greet(person: String) {
    print("Hello, \(person)!")
}
```

### in-out variables
- It modifies the argument

``` swift
func swapTwoInts(_ a: inout Int, _ b: inout Int) {
    let temporaryA = a
    a = b
    b = temporaryA
}
```

### Closures (lambdas)