# Welcome to the kopama wiki!

## Introduction

With kopama you can use pattern matching in `when` expressions, like this:

```kotlin
val s = "test"
when(match(s)) {
  isNull -> println("the String is null")
  eq("Bob") -> println("it is Bob!")
  startsWith("t") -> println("the String starts with 't'")
  else
}
```

Note that you need to call the `match` function.

You can also use patterns by themselves by calling their `test` function, e.g. `startsWith("cat").test("caterpillar")`, which will give you a `true` as result.

There are many more patterns, especially for working with collections and for destructuring data classes.

One important point is that pattern matching is not type safe. You can test things that make absolutely no sense, like `startsWith("cat").test(47)`, but this will just result in `false`, not in a compile-time or runtime error.

 
