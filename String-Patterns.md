These patterns work specifically with strings. Note that some of the collection
patterns and indexed access work for `CharSequences` (and hence for strings) as well.

## eqIgnoreCase(&lt;string&gt;)

Checks if the strings are equal when compared in a case-insensitive manner, e.g. 
`eqIgnoreCase("ALICE").test("aLiCe")` is true.

## startsWith(&lt;string&gt;) and endsWith(&lt;string&gt;)

Checks if the given string starts or ends with the argument, e.g. 
`startsWith("Al").test("Alice")` matches.

## regex(&lt;string&gt;)

Checks if the given string matches the regex argument, e.g. 
`regex("Ali[abc]e").test("Alice")` matches.
