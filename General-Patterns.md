# General Patterns

Here we talk about patterns that are applicable for all kind of objects.

### any ###

Matches all inputs, it is always true (including `null`).

### isNull

Tests whether the given object is null, e.g. `isNull.test(null)` matches, but `isNull.test(42)` not.

### isA(&lt;class or interface&gt;)

Checks whether the given object is an instance of the class / implements the interface. Note that you can use both Kotlin's `KClass<*>` as well as `java.util.Class<*>`. Example: `isA(String::class).test("aString")` is true.

### isSame(&lt;object&gt;)

Checks whether both objects are the same instance. `isSame(a).test(b)` is only true when `a === b`.

### eq(&lt;object&gt;)

Checks whether both objects are equal, so e.g. `eq(42).test(42)` is true. Note that you don't need to write out `eq()` in some destructuring patterns, e.g. `"Person"(eq("John"), eq("Doe"))` can be written shorter as `"Person"("John", "Doe")`.  

### oneOf(&lt;list of objects&gt;)

Checks if the object is equal to one in the list, e.q. `oneOf("Alice", "Bob", "Charlie").test("Bob")` is true. 

### hasToString(&lt;string&gt;)

Checks whether `object.toString()` is equal to the given string. Example `hasToString("42").test(42)` is true.

### Comparisons

For comparable objects, you can use `lt` (less than), `le` (less or equal), `gt` (greater than) and `ge` (greater or equal). Example: `lt(12).test(10)` matches.


