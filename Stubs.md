Stubs define how a method should act during a test.
Typically, stubs are simple one-liners that return a value or perform a simple action.
However, that doesn't mean they can't be more advanced.
Stubs can have argument constraints and behave differently depending on arguments passed.

**Note:** This documentation describes the syntax introduced in Spectator v0.11.

Types of Stubs
--------------

There are a variety of stubs that perform different actions when they are invoked.
The available types are listed below.

- Nil stub - Does nothing and returns nil.
- Value stub - Returns a static value.
- Multi-value stub - Returns one of a set of values.
- Exception stub - Raises an exception.
- Proc stub - Calls a proc and returns its value as the method's return value.

More types of stubs may be added in the future.

Defining Stubs
--------------

There are multiple ways to define stubs.
Use whichever is easiest and makes the most sense for your use case.

### `allow`

The `allow` method takes a stubbable object (mock or double) as an argument.
It is the basis for a [fluent interface method chain](https://en.wikipedia.org/wiki/Fluent_interface).
`allow` should be followed by `to` and then a description of what the stub will do.

```crystal
allow(dbl).to ...
```

This is similar to the `expect` syntax:

```crystal
expect(dbl).to ...
```

What follows `to` is a method chain that defines/builds the stub.
Spectator provides the `receive` method to start this process, but other methods could be defined.

`receive` takes one argument - the name of the method the stub applies to as a symbol.

```crystal
allow(dbl).to receive(:something)
```

This is the minimum needed to define and apply a stub.
With this code, a nil stub is defined.
When `dbl.something` is called, the stub will be invoked, simply returning nil.
The following methods cannot be stubbed: `initialize`, `finalize`, `class`, and `allocate`.

**Note:** Stubs apply to all methods with the same name (overloads).
To distinguish them, use the [`with` modifier](#with).

`receive` accepts a block, which it will call to evaluate the value returned by the method being stubbed.
This creates a proc stub.

```crystal
allow(dbl).to receive(:current_time) { Time.utc }
```

**Protip:** If you find yourself reusing the same stub, define a [helper method](Helper-Methods) for it.

```crystal
double :time_double, time_in: Time.utc(2016, 2, 15, 10, 20, 30)

def receive_time_in_utc
  receive(:time_in).with(:utc).and_return(Time.utc)
end

it "returns the time in UTC" do
  dbl = double(:time_double)
  allow(dbl).to receive_time_in_utc
  expect(dbl.time_in(:utc).zone.name).to eq("UTC")
end
```

### Modifiers

The fluent interface is used to build stubs.
After using `receive`, modifiers can be applied to change the behavior of the stub.
Here's a list of the modifiers Spectator provides:

#### `and_return`

Sets the value that the stub will return when the method is called.
The typical usage of this stub is to provide a single argument.
That argument is the value that will be returned.

```crystal
allow(dbl).to receive(:something).and_return(42)
expect(dbl.something).to eq(42)
```

`and_return` accepts multiple arguments.
In this case, the arguments are used as a list of values to iterate through for successive calls to the method.
When the list is exhausted, the last argument is repeatedly returned.

```crystal
allow(dbl).to receive(:something).and_return(1, 2, 3)
expect(dbl.something).to eq(1)
expect(dbl.something).to eq(2)
expect(dbl.something).to eq(3)
expect(dbl.something).to eq(3)
```

**Note:** The type of argument must match the return type in the mock/double definition otherwise a `TypeCastError` will occur.

#### `and_raise`

Raises the specified exception.
This modifier has multiple overloads providing flexibility for defining the exception to raise.
With no arguments, an `Exception` with no message is raised.
Here are the usages:

```crystal
allow(dbl).to receive(:something).and_raise                                # Raise `Exception` with no message.
allow(dbl).to receive(:something).and_raise(IO::Error)                     # Raise `IO::Error` with no message.
allow(dbl).to receive(:something).and_raise(KeyError, "Missing key: :foo") # Raise `KeyError` with the specified message.
exception = ArgumentError.new("Malformed")
allow(dbl).to receive(:something).and_raise(exception)                     # Raise `exception`.
```

#### `with`

Specifies a constraint on the arguments.
Stubs with a constraint will only be used if the arguments passed to the method match the constraint.
Multiple stubs for the same method can be defined by using different argument constraints.
Stubs without constraints should be defined first so that they're used as a fallback.

```crystal
allow(dbl).to receive(:answer?).and_return(false)
allow(dbl).to receive(:answer?).with(42).and_return(true)
expect(dbl.answer?(42)).to be_true
expect(dbl.answer?(5)).to be_false
```

Multiple arguments and keyword arguments can be specified.
Those arguments will use [case matching](https://crystal-lang.org/reference/1.5/syntax_and_semantics/case.html).

```crystal
allow(dbl).to receive(:answer?).with(Int, key: /foo/).and_return(true)
expect(dbl.answer?(42, key: "foobar")).to be_true
```

`with` accepts a block, similar to to `receive`.
This creates a proc stub with an argument constraint.

```crystal
allow(dbl).to receive(:time_in).with(:utc) { Time.utc }
```

The `with` modifier can be used before or after `and_x` modifiers.

### Expect-Receive Syntax

It's fairly common to define a stub and check that it was called.
For instance, ensuring a method calls into another type a specific way.

```crystal
class Driver
  def doit(thing)
    thing.call
  end
end

describe Driver do
  describe "#doit" do
    double :thing, call: 5

    it "calls thing.call" do
      thing = double(:thing)
      allow(thing).to receive(:call).and_return(42)
      subject.doit(thing)
      expect(thing).to have_received(:call)
    end
  end
end
```

In this case, the `allow` and `expect` statements can be merged into an "expect-receive" statement.

```crystal
it "calls thing.call" do
  thing = double(:thing)
  expect(thing).to receive(:call).and_return(42)
  subject.doit(thing)
end
```

Using this syntax will check that the stub was called some time before the end of the example.
It is effectively the same as using [`to_eventually`](Deferred-Expectations):

```crystal
it "calls thing.call" do
  thing = double(:thing)
  allow(thing).to receive(:call).and_return(42)
  expect(thing).to_eventually have_received(:call)
  subject.doit(thing)
end
```

The expect-receive syntax supports all modifiers (`and_return`, `with`, etc.).

```crystal
expect(dbl).to receive(:answer?).with(42).and_return(true)
```

Default Stubs
-------------

Default stubs are stubs that are used when no other stub defined after it applies.
These are defined in the `mock` and `double` methods and blocks.
Default stubs can be used to redefine behavior without calling `allow` multiple times with the same stub.
It also keeps the stub with the mock or double definition instead of a place like a `before_each` hook.

```crystal
double :my_double, foo: "foo" do # Default stub for #foo
  # Default stub for #bar
  stub def bar
    "bar"
  end
end

it "does something" do
  dbl = double(:my_double)
  expect(dbl.foo).to eq("foo")
  expect(dbl.bar).to eq("bar")

  # Overriding initial defaults.
  dbl = double(:my_double, foo: "FOO", bar: "BAR")
  expect(dbl.foo).to eq("FOO")
  expect(dbl.bar).to eq("BAR")
end
```