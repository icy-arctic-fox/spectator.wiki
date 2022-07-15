Mocks and doubles can have expectations performed on them.
In RSpec, this is known as a [Spy](https://relishapp.com/rspec/rspec-mocks/v/3-8/docs/basics/spies).
In Spectator, this is functionality built into all doubles and mocked types.

`have_received`
---------------

The `have_received` matcher tests whether a stub has been called.
This is useful when you expect the test subject to interact with the double or mock in a pre-defined way, such as an interface.
Provide the name of the method that should have been called to the `have_received` matcher.

```crystal
dbl = double(:my_double)
dbl.foo
expect(dbl).to have_received(:foo)
```

Arguments can be checked by appending the `with()` modifier to the matcher.

```crystal
dbl = double(:my_double)
dbl.foo(42)
expect(dbl).to have_received(:foo).with(42)
```

The arguments in `with` are checked with the case equality operator `===`, so basic pattern matching can be performed.

```crystal
dbl = double(:my_double)
dbl.foo(42, "foobar")
expect(dbl).to have_received(:foo).with(Int32, /foo/)
```

The number of times a method is called can also be defined.
Add one of the following modifiers to the `have_received` matcher:

- `once`
- `twice`
- `exactly(n).times`
- `at_least(n).times`
- `at_most(n).times`
- `at_least_once`
- `at_least_twice`
- `at_most_once`
- `at_most_twice`

For example:

```crystal
dbl = double(:my_double)
3.times { dbl.foo }
expect(dbl).to have_received(:foo).exactly(3).times
```

`receive`
---------

The `receive` matcher is short-hand for `have_receive` and defining a stub.
It uses [deferred expectations](Deferred Expectations).
It defines a stub that behaves like the expectation.

```crystal
dbl = double(:my_double)
expect(dbl).to receive(:answer).and_return(42)
dbl.answer
```

See also [expect-receive syntax](Stubs#expect-receive-syntax)