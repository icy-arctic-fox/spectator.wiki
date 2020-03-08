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

- [Equality](Equality-Matchers)
- [Comparison](Comparison-Matchers)
- [Type](Type-Matchers)
- [String](String-Matchers)
- [Collection](Collection-Matchers)
- [Truthy](Truthy-Matchers)
- [Error](Error-Matchers)
- [Yield](Yield-Matchers)
- [Output](Output-Matchers)
- [Misc.](Other-Matchers)
- [Compound](Compound-Matchers)
- [Predicate](Predicate-Matchers)
- [Stubs](Stub-Expectations)