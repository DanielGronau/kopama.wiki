These are patterns that can be applied to iterables, collections, arrays, 
sequences and char sequences like `String` (which act like lists of characters),
sometimes also to maps.

## size(&lt;integer&gt;)

Checks whether the given collection etc. has a given size or length,
e.g. `size(3).test(listOf(4, 5, 6))` is true. Works for maps as well.

## empty

Checks whether the given collection, map etc. is empty, or the given `String`
is blank, e.g. `empty.test(mapOf<Int, String>())` is true.

## contains(&lt;object&gt;)

Tests if the given collection etc contains a certain value, for maps
it checks whether a key exists.
E.g. `contains('t').test("cat")` matches.

## all(&lt;pattern&gt;)

Checks if the given pattern matches for all elements, e.g.
`all(gt(5)).test(arrayOf(7,9,15,12))` is true. Note that the patterns
returns true when checked against empty collections.

## exists(&lt;pattern&gt;)

Checks if the given pattern matches for at least one element, e.g.
`exists(gt(5)).test(sequenceOf(1,-9,15,0))` is true. Note that the patterns
returns false when checked against empty collections.

## none(&lt;pattern&gt;)

Checks if none of the elements matches the given pattern, e.g.
`none(gt(5)).test(setOf(-7,-9,1,4))` is true. Note that the patterns
is true when checked against empty collections.

## Map patterns: allKeys(&lt;pattern&gt;), existsKey(&lt;pattern&gt;), noKey(&lt;pattern&gt;), allValues(&lt;pattern&gt;), existsValue(&lt;pattern&gt;), noValue(&lt;pattern&gt;)
These patterns work like the three patterns above, applied to the keys or
 values of a Map. E.g. `existsKey(gt(5)).test(mapOf(6 to "x", 3 to "y"))` 
is true.
