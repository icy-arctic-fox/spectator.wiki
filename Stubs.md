Stubs define how a method should act during a test.
Typically, stubs are simple one-liners that return a value or perform a simple action.
However, that doesn't mean that can't be more advanced.

Declaring a Stub
----------------

Stubs must be declared in the `double` and `mock` blocks before they can be used.
For instance:

```crystal
double :my_double do
  stub answer : Int32
end
```

Stubs are declared similar to an abstract method.
The declaration takes the form:

```crystal
stub method_name(arguments) : ReturnType
```

The return type must be specified.
If omitted, it is assumed to be nil.

**Note:** If a stub has no implementation, and an attempt is made to call it, an error will be raised.


When defining a stub for a mock, the signature has to match exactly the source method, as it's written.
If there's a type annotation on a parameter, then the stub has to have it as well.
Same with a return argument.
This is necessary because Crystal sees a method with a type annotation as different from one without.
Spectator takes the stub literally and attempts to overwrite the existing method.
If the signature doesn't match, Crystal considers it a different method.

```crystal
# All of these methods are different, despite having the same name and one argument.
# This is why the stub must match the exact signature of the original method.

def send(msg); end
def send(msg : Message); end
def send(msg : String); end
```

### Default Implementation

Stubs can have a default implementation.
The default implementation is called when no other implementations have been given for the stub.
This can reduce the amount of code written.
To define a default implementation, provide a method body to the stub declaration.
The return type can be omitted in this case.

```crystal
stub answer { 42 }
```

For multiple lines, use the `do ... end` syntax.

```crystal
stub answer do
  # Some complicated computation
  42
end
```

Default implementations can reference the [subject, values defined with `let` and `let!`](Subject), and [helper methods](Helper Methods).

Implementing a Stub
-------------------

After a stub has been declared, it can be implemented in a test (or a [hook](Hooks)).
This syntax follows [RSpec's](https://relishapp.com/rspec/rspec-mocks/v/3-8/docs/configuring-responses).

The `allow()` method is used to specify which double/mock to operate on.
Then the stub can be implemented by "allowing" the double/mock to receive the method call.
This is done with the `receive()` method.
Lastly, an action should be defined - what the stub will do.
There are various methods that define a stub's behavior.
They are covered belowed.
Finally an example:

```crystal
dbl = double(:my_double)
allow(dbl).to receive(:answer).and_return(42)
```

In the above example, a double `dbl` is created based on a previously defined double `:my_double`.
Then an implementation for the `:answer` stub is defined to return 42.
The `allow()` method only implements the stub on the instance `dbl`.
Now if anything calls `answer()` on `dbl`, 42 will be returned.
The stub's implementation will be active just for the test it is defined for.
If you don't want to reimplement the stub for multiple tests, consider using a default implementation.

```crystal
it "does something" do
  dbl = double(:my_double)
  allow(dbl).to receive(:answer).and_return(42)
  expect(dbl.answer).to eq(42)
end
```

Omitting the implementation method (e.g. `and_return`) will default to returning nil.

```crystal
it "does something" do
  dbl = double(:my_double)
  allow(dbl).to receive(:do_something)
  expect(dbl.do_something).to be_nil
end
```

### `and_return`

The `and_return()` method implements the stub by having it return a value.
The type of value returned must match the return type in the stub's declaration.

```crystal
double :my_double do
  stub to_s : String
end

it "stringifies" do
  dbl = double(:my_double)
  allow(dbl).to receive(:to_s).and_return("foobar")
  expect(dbl.to_s).to eq("foobar")
end
```

Multiple arguments can be provided to `and_return()`.
In this case, consecutive calls to the stub will return the next argument.
When called more times than there are arguments, the last argument will be repeated.

```crystal
it "returns gibberish" do
  dbl = double(:my_double)
  allow(dbl).to receive(:to_s).and_return("foo", "bar", "baz")
  expect(dbl.to_s).to eq("foo")
  expect(dbl.to_s).to eq("bar")
  expect(dbl.to_s).to eq("baz")
  expect(dbl.to_s).to eq("baz")
end
```

Lastly, providing no arguments will have the stub return nil.

```crystal
it "returns nil" do
  dbl = double(:my_double)
  allow(dbl).to receive(:do_something).and_return
  expect(dbl.do_something).to be_nil
end
```

### `and_raise`

The `and_raise()` method implements the stub by having it raise an error.
There are three variants of this method.

```crystal
and_raise(exception)
and_raise(message)
and_raise(exception_type, *args)
```

**Note:** The return type for these stubs can be anything.

The first, `and_raise(exception)` takes an already initialized exception and raises it.

```crystal
it "raises an error" do
  dbl = double(:my_double)
  allow(dbl).to receive(:oops).and_raise(DivisionByZeroError.new)
  expect { dbl.oops }.to raise_error(DivisionByZeroError)
end
```

The second variant, `and_raise(message)` takes a string and raises an `Exception` with the message set to the string.

```crystal
it "raises an error" do
  dbl = double(:my_double)
  allow(dbl).to receive(:oops).and_raise("Something broke")
  expect { dbl.oops }.to raise_error(/Something broke/)
end
```

And the last variant, `and_raise(exception_type, *args)` creates the given type with optional arguments and raises it.

```crystal
it "raises an error" do
  dbl = double(:my_double)
  allow(dbl).to receive(:oops).and_raise(ArgumentError, "Size must be > 0")
  expect { dbl.oops }.to raise_error(ArgumentError, /Size/)
end
```

### `and_call_original`

The `and_call_original()` method tells a stub to call the original implementation of the method.
This is typically used with [mocks](Mocks) and specific combinations of arguments.

```crystal
class MyType
  def foo
    "foo"
  end
end

mock MyType do
  stub foo
end

it "calls the original" do
  instance = MyType.new
  allow(instance).to receive(:foo).and_call_original
  expect(instance.foo).to eq("foo")
end
```

### Short-hand for Multiple Stubs

The `receive_messages()` method can be used to quickly define multiple stubs and their return values.
For instance:

```crystal
double :my_double do
  stub method_a : Symbol
  stub method_b : Int32
  stub method_c : String
end

it "does something" do
  dbl = double(:my_double)
  allow(dbl).to receive_messages(method_a: :foo, method_b: 42, method_c: "foobar")
  expect(dbl.method_a).to eq(:foo)
  expect(dbl.method_b).to eq(42)
  expect(dbl.method_c).to eq("foobar")
end
```

### Custom Implementation

Sometimes a stub needs to do something a bit more advanced, or something that isn't supported natively by Spectator.
This can be achieved by providing a block to the `receive()` method.
The contents of the block will be executed when the stub is called.

```crystal
it "does something" do
  dbl = double(:my_double)
  allow(dbl).to receive(:foo) { "foo" }
  expect(dbl.foo).to eq("foo")
end
```

Arguments
---------

Stubs can accept arguments.
They can even have type restrictions on arguments.
Arguments can be used in the default implementation without block arguments.

```crystal
double :my_double do
  stub add(a, b) { a + b }
end
```

By default, when defining the implementation of a stub, arguments are ignored.
For instance:

```crystal
it "adds two numbers" do
  dbl = double(:my_double)
  allow(dbl).to receive(:add).and_return(7)
  expect(dbl.add(1, 2)).to eq(7)
end
```

Notice how the arguments weren't used add all (otherwise the answer might have been 3).
Sometimes, it is necessary for a stub to behave differently when given specific arguments.
That is where the `with()` method comes in.
It accepts any arguments that are expected to be received with the method call.
This allows defining different behavior based on arguments.

```crystal
double :my_double do
  stub do_something(arg) { arg } # Return the argument by default.
end

it "does basic matching" do
  dbl = double(:my_double)
  allow(dbl).to receive(:do_something).with(1).and_return(42)
  allow(dbl).to receive(:do_something).with(2).and_return(22)
  expect(dbl.do_something(1)).to eq(42)
  expect(dbl.do_something(2)).to eq(22)
end
```

This can be used in conjunction with the `and_call_original` to fallback to the default implementation for specific arguments.

```crystal
double :my_double do
  stub do_something(arg) { arg } # Return the argument by default.
end

it "can call the original" do
  dbl = double(:my_double)
  allow(dbl).to receive(:do_something).with(1).and_return(42)
  allow(dbl).to receive(:do_something).with(2).and_call_original
  expect(dbl.do_something(1)).to eq(42)
  expect(dbl.do_something(2)).to eq(2)
end
```

Alternatively, a default can be given that doesn't match arguments, by omitting the `with()` method.

```crystal
double :my_double do
  stub do_something(arg) { arg } # Return the argument by default.
end

it "falls back to the default" do
  dbl = double(:my_double)
  allow(dbl).to receive(:do_something).and_return(22)
  allow(dbl).to receive(:do_something).with(1).and_return(42)
  expect(dbl.do_something(1)).to eq(42)
  expect(dbl.do_something(2)).to eq(22)
  expect(dbl.do_something(3)).to eq(22)
end
```

The arguments are checked using the case equality operator `===`.
This allows for basic pattern matching with arguments.

```crystal
double :my_double do
  stub do_something(arg) { arg } # Return the argument by default.
end

it "does advanced matching" do
  dbl = double(:my_double)
  allow(dbl).to receive(:do_something).with(Int32).and_return(42)
  allow(dbl).to receive(:do_something).with(String).and_return("foobar")
  allow(dbl).to receive(:do_something).with(/hi/).and_return("hello there")
  expect(dbl.do_something(1)).to eq(42)
  expect(dbl.do_something("foo")).to eq("foobar")
  expect(dbl.do_something("hi there")).to eq("hello there")
end
```