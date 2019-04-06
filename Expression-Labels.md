Spectator will attempt to capture and use expression labels whenever possible.
Expression labels is the literal text or code in the spec being examined.
It's easier to explain with an example.

Say we're testing a bowling application.
The user rolls the ball and knocks down pins.
We have an object that tracks how many pins are left.

```crystal
pins = Pins.new # Start with 10 pins.
pins.knock_down([1, 2, 3, 4, 5, 6, 8, 9]) # Knock down all but 7 and 10.
expect(pins.remaining).to eq(2)
```

Say that there's a bug and `pins.remaining` is not 2.
The test will fail and the result displayed.
Without labels, the output would look something like this:

```text
Failure: 4 does not equal 2

  expected: 2
    actual: 4
```

It can be pieced together that `pins.remaining` was 4 and should have been 2.
While not terribly difficult to decipher what's wrong, it could be better.
This is where labels come into play.
Take the same failure, but now with labels:

```text
Failure: pins.remaining does not equal 2

  expected: 2
    actual: 4
```

Notice that `pins.remaining` is used instead of the value.
The contents of the `expect()` call is used for the label.
This makes it clearer what was actually being checked.

These labels are captured by macros in Spectator during compilation.
Only macros can do this, so any method (not a macro) won't be able to capture an expression label.
There are some places in Spectator that can't use labels.
The primary ones are the [should](Should) syntax and `be OPERATOR` matchers.