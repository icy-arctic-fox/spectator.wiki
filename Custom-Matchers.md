Spectator does not currently support a DSL for custom matchers like [RSpec does](https://relishapp.com/rspec/rspec-expectations/v/3-8/docs/custom-matchers/define-a-custom-matcher).
For now, to implement a custom matcher, a sub-class of a `Matcher` should be made.
There are utility classes that make this process easier for simple matchers.
Most of the time, these can be used instead.

A typical custom matcher will look something like this:

```crystal
# Sub-type of Matcher to suit our needs.
# Notice this is a struct.
struct MultipleOfMatcher(ExpectedType) < Spectator::Matchers::ValueMatcher(ExpectedType)
  # Short text about the matcher's purpose.
  # This explains what condition satisfies the matcher.
  # The description is used when the one-liner syntax is used.
  def description : String
    "is a multiple of #{expected.label}"
  end

  # Checks whether the matcher is satisifed with the expression given to it.
  private def match?(actual : TestExpression(T)) : Bool forall T
    actual.value % expected.value == 0
  end

  # Message displayed when the matcher isn't satisfied.
  # The message should typically only contain the test expression labels.
  private def failure_message(actual) : String
    "#{actual.label} is not a multiple of #{expected.label}"
  end

  # Message displayed when the matcher isn't satisfied and is negated.
  # This is essentially what would satisfy the matcher if it wasn't negated.
  # The message should typically only contain the test expression labels.
  private def failure_message_when_negated(actual) : String
    "#{actual.label} is a multiple of #{expected.label}"
  end
end

# The DSL portion of the matcher.
# This captures the test expression and creates an instance of the matcher.
macro be_a_multiple_of(expected)
  %test_value = ::Spectator::TestValue.new({{expected}}, {{expected.stringify}})
  MultipleOfMatcher.new(%test_value)
end
```

and can be used like:

```crystal
expect(9).to be_a_multiple_of(3)
# or negated:
expect(5).to_not be_a_multiple_of(2)
```

Don't fret the details, they'll be explained below.

Creating a Simple Matcher
=========================

TODO

Value Matcher
-------------

TODO

Matcher without an Expected Value
---------------------------------

TODO

Matcher Inner-workings
======================

TODO

Match Data
----------

TODO

Negation
--------

TODO

Advanced Matchers
=================

TODO

Providing Custom Values in Output
---------------------------------

TODO