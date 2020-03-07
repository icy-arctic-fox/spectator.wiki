Expectations can be deferred.
This means they are tested after everything else has finished, such as hooks, and just before the test ends.
There is a form for positive and negative expectations.

```crystal
expect(ACTUAL).to_eventually MATCHER
expect(ACTUAL).to_never MATCHER
expect(ACTUAL).never_to MATCHER # Alternate wording to help with grammar.
```

There are also methods for the [should syntax](Should).

```crystal
ACTUAL.should_eventually MATCHER
ACTUAL.should_never MATCHER
```

As mentioned before, deferred expectations as checked after hooks.

```crystal
let(array) { [] of Int32 }
after_each { array << 1 }

it "pushes an element onto the array" do
  expect(array).to_eventually eq([1])
end
```