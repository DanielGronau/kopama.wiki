These patterns can be used to combine existing ones. Most of them can be written
in infix notation.

## !&lt;pattern&gt; 

The "not" operator inverts the given pattern, e.g. `!eg(23).test(42)` matches
because `eg(23).test(42)` doesn't.

## &lt;pattern&gt; and &lt;pattern&gt;

Matches only when both patterns match, e.g. 
`(startsWith("poo") and (endsWith("l")).test("pool")` matches.

## &lt;pattern&gt; or &lt;pattern&gt;

Matches only when at least one of the patterns matches, e.g. 
`(startsWith("poo") or (endsWith("x")).test("pool")` matches.

## &lt;pattern&gt; xor &lt;pattern&gt;

Matches only when exactly one of the patterns matches, e.g. 
`(startsWith("poo") xor (endsWith("l")).test("pool")` doesn't match.

## allOf(&lt;list of patterns&gt;)

A generalization of `and`, where all given patterns have to match. Note that 
`allOf().test("x")` is true.

## anyOf(&lt;list of patterns&gt;)

A generalization of `or`, where all given patterns have to match. Note that 
`anyOf().test("x")` is false.
