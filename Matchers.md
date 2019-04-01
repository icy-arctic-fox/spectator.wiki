Matchers check whether some expected value or block behaves as described in the spec.
They are essentially assertions in other test frameworks.
There are many different types of matchers.

Matchers are generally created and passed to an "expectation partial."
They follow (are passed to) the `#to` or `#to_not` method of `expect`.
Or the `should` or `should_not` method when the "should" syntax is used.

For instance:

```crystal
expect(foo).to eq(bar)
#              ^^^^^^^ This is the matcher.
```

Similar to the `Regex` class,
matchers return `MatchData` when they are used.
The match data includes information such as:
whether the match was successful, expected and actual values, and messages for output.

Matchers can be grouped into the following categories.
For a list of available matchers and what they do, check the links below.

- [Equality](Matchers/Equality-Matchers)
- [Comparison](Matchers/Comparison-Matchers)
- [Type](Matchers/Type-Matchers)
- [String](Matchers/String-Matchers)
- [Collection](Matchers/Collection-Matchers)
- [Truthy](Matchers/Truthy-Matchers)
- [Error](Matchers/Error-Matchers)
- [Yield](Matchers/Yield-Matchers)
- [Output](Matchers/Output-Matchers)
- [Misc.](Matchers/Other-Matchers)
- [Compound](Matchers/Compound-Matchers)
- [Predicate](Matchers/Predicate-Matchers)