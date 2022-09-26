## Capturing in when Expressions

The `capture()` pattern accepts all inputs of a given type,
but also stores them. When you define a variable holding this capture pattern,
you can access the captured input on the right side of the when-case:

```kotlin
val p = Person("Alice", "Cooper", 74)
val ageCapture = capture<Int>()
val age = when (match(p)) {
    Person::class("Mick", "Jagger", ageCapture) -> ageCapture.value
    Person::class("Alice", "Cooper", ageCapture) -> ageCapture.value
    else -> 0
}
```

As you can see, you can reuse the capture pattern in different when-cases.
Please make sure that you __use a capture variable only once__ on the left side
of a when-case, when you read from that capture pattern on the right side.

If the captured value is not of the given type, the pattern will fail, e.g.
`capture<Int>().test("x")` is false.

Note that the captured type can't be nullable, and that attempting to access a value
before a capture took place will result in a `UninitializedPropertyAccessException`.

## Capturing in the stand-alone DSL 

The capture mechanism for the DSL is similar, but you can define the capture variable in the lambda body of the match function:

```kotlin
val p = Person("Alice", "Cooper", 74)
val age: Int = match(p) {
    val ageCapture = capture<Int>()
    Person::class("Mick", "Jagger", ageCapture) then { ageCapture.value }
    Person::class("Alice", "Cooper", ageCapture) then { ageCapture.value }
    otherwise { 0 }
}
```

## Nesting

One area where capture patterns can be helpful are nested when-expressions:  

```kotlin
val painting = Painting("The Scream", 1893, Person("Edvard", "Munch", 30))
val painterCapture = capture<Person>()
when(match(painting)) {
    Painting::class(any, ge(1850), painterCapture) -> 
        when(match(painterCapture.value)) {
           Person::class("Edvard", "Munch", any) -> ...
           ...
        }
}
```
