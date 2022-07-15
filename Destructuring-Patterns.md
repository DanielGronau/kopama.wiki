Destructuring patterns can be used to apply patterns not on the 
given object, but on its parts.

## Destructuring Pattern

If you want destructure a data class, a class having `componentN` methods,
or a collection, you can do the following:

```kotlin
data class Person(val firstName: String, val lastName: String, val age: Int)

Person::class("Alice", startsWith("Co"), gt(70))
    .test(Person("Alice", "Cooper", 78))
```
First, you have to specify the class you expect. This can be a
superclass, too. Then, you give patterns for every `componentN`
method of the expected class. These methods are automatically
generated for `data` classes, and some Kotlin library classes
have them too. Of course, you can add them to your classes as
well to make matching easier.

Note that you don't have to write `eq("Alice")` in the example 
above, because non-pattern arguments will be converted to 
`eq()` patterns.

Destructuring can be done with collections as well, matching
the first few elements:

```kotlin
List::class(lt(5), 7, gt(3)).test(listOf(1, 7, 15, 9))
```
If you have __more__ pattern arguments as the class has 
`componentN` methods (or elements in case of collections),
the whole pattern will fail. However, if you have __less__ patterns,
only these will be matched. E.g. this is true, even though `Person`
has 3 components:

```kotlin
Person::class("Alice", startsWith("Co"))
    .test(Person("Alice", "Cooper", 78))
```

## split(&lt;patterns&gt;)

The split pattern works exactly the same as the destructuring 
pattern, except that there is no test whether the object is of a 
certain class:

```kotlin
data class Person(val firstName: String, val lastName: String, val age: Int)

split("Alice", startsWith("Co"), gt(70))
    .test(Person("Alice", "Cooper", 78))
```

## Indexed Access: &lt;pattern&gt;[arg]

There are several possible argument types you can use:

### Int as Element Index

For classes with `componentN` methods or collections, you can
use the "index" of the part you want to access. Note that
collections are 0-based while data classes etc. are 1-based.
The following example checks if the last name of a person
contains `"oo"`:

```kotlin
data class Person(val firstName: String, val lastName: String, val age: Int)

contains("oo")[2].test(Person("Alice", "Cooper", 78))
```
This pattern checks if the second element of a list is equal to 4:

```kotlin
eq(4)[1].test(listOf(1, 4, 9, 16))
```

### KProperty for Property or KFunction for Method

The `KProperty` of a property or `KFunction`of an argument-less 
method can be used as key:

```kotlin
gt(70)[Person::age].test(Person("Alice", "Cooper", 78))

startsWith("Person")[Person::toString].test(Person("Alice", "Cooper", 78))
```

Nesting can be done by using multiple accessors, but 
__in reverse order__:

```kotlin
lt(10)[String::length][Person::firstName].test(Person("Alice", "Cooper", 78))
```
At the moment, extension properties and extension methods are
__not__ supported.

### String as Property or Method Name

The name of a property or argument-less method can be also
given as string (although the typed version above should be preferred):

```kotlin
gt(70)["age"].test(Person("Alice", "Cooper", 78))
```

Nesting is possible, denoted by a `.`:

```kotlin
lt(10)["firstName.length"].test(Person("Alice", "Cooper", 78))
```
At the moment, extension properties and extension methods are
__not__ supported.

### Key Type for Maps

If you match against a `Map`, the argument can be of the key type,
in order to test the pattern against the value stored under this key:

```kotlin
gt(150)["price"].test(mapOf("productId" to 1454, "price" to 174)) 
```

Here, the value for the key "price" will be tested against the
given pattern. Of course, the match fails if the key doesn't
exist in the map.

## &lt;pattern&gt; on &lt;lambda&gt;

Sometimes, the possibilities above are not sufficient to match a pattern,
because you would need a different way to destructure an object, or even to perform some
kind of calculation. For this, the `on` operator can be used.

```kotlin
val person = Person("Alice", "Cooper", 74)
when(match(person)) {
    eq(5) on { person: Person -> person.firstName.length } -> ...
    gt(5).on<Person>{ it.firstName.length } -> ...
    eq("Alice") on Person::firstName -> ... 
    ...
} 
```

The argument type of the lambda cannot be inferred, so you have to specify it
either at the argument, or as the generic type of `on` (in that case you can't 
use infix notation). 

The third case is similar to using `eq("Alice")[Person::firstName]`, however 
it works also for extension functions etc.

Using this operator should be considered to be the last resort, not only 
because of the awkward syntax but also because using a lambda may easily 
introduce hard to detect errors. As an alternative, consider to use custom
patterns instead.


