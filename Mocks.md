Mocks are types that can replace their real counterpart.
They can be used when there's a type restriction.
All methods of a mocked type can be replaced, redefined, and changed.
Mocks can be used on classes (abstract and concrete) and abstract structs.
Concrete structs cannot be mocked (see [Injecting Mocks](#injecting-mocks) for an alternative).
Modules cannot be mocked at this time, but the ability may be added in the future.

**Note:** This documentation describes the syntax introduced in Spectator v0.11

Defining a Mock
---------------

Mocks must be defined outside of a test before they can be instantiated.
This can be done by using the `mock` keyword.
It takes at least one argument - the type to be mocked.

```crystal
class MyClass
  def something
    # ...
  end
end

describe "#something" do
  # Define a mock for MyClass.
  mock MyClass

  it "does something" do
    # Use mock here.
  end
end
```

To make it clearer, `def_mock` can be used instead of `mock` to define a mock.

```crystal
def_mock MyClass
```

### Method Inheritance

The mock will inherit every method from the original type (and its ancestors).
The methods will have additional logic to handle stubbing.
Unlike [doubles](Doubles), mocks will not handle any and all method calls.
Mocks will only handle method calls for methods defined in the original type.
Attempts to call a method that doesn't exist will produce a compile-time error.

```crystal
class MyClass
  def something
  end
end

mock MyClass

it "does something" do
  mock = mock(MyClass)
  mock.something("test") # Compiler error, #something doesn't take an argument.
  mock.undefined         # Compiler error, #undefined doesn't exist in MyClass.
end
```

### Abstract Types

Mocking an abstract type will produce a concrete type.
Attempting to call an abstract method that hasn't been stubbed in the mock will raise an error.

```crystal
abstract class MyClass
  abstract def something : String
end

mock MyClass

it "does something" do
  mock = mock(MyClass)
  # allow(mock).to receive(:something).and_return("test") # Uncomment this line to fix.
  mock.something # Compiles, but raises an error.
end
```

A limitation of abstract methods is that the return type must be specified.
It either needs to be defined as a type restriction in the original abstract type, or in the mock.

### Default Stubs

After the type's name in the `mock` call, default stubs can be provided with key-value pairs (keyword arguments).

```crystal
mock MyClass, answer: 42, foo: "bar"
```

This is a quick way to define default stubs.
The key is the method name and the value is the return value.
Stubs defined in this way will respond to any call with the same method name (overloaded method).
For instance, calling `answer`, `answer("test")` and `answer(key: "value")` will return 42.
Even passing a block to `answer` will return 42 (though the block won't be yielded to).

Stubs defined with key-value pairs (keyword arguments) are generally static.
To define more complex and stricter default stubs, provide a block.

The syntax for defining a default stub is to define a method like normal (with `def`) and prefix it with `stub`.
For example:

```crystal
stub def some_method(arg)
  # ...
end
```

Here's a sample of some default stubs:

```crystal
mock MyClass do
  stub def current_time
    Time.utc
  end

  stub def exact_args(arg1, *, kwarg)
    "#{kwarg}: #{arg1}"
  end

  stub def do_twice
    yield
    yield
  end
end
```

The key-value pairs (keyword arguments) and block-based stubs can be combined, even with the same method name.

```crystal
mock MyClass, answer: 42 do
  stub def answer(arg1, arg2)
    arg1 + arg2
  end

  stub def non_answer
    0
  end
end
```

In the example above, calling `answer(1, 2)` will return 3, but with any other arguments, it will return 42.
Stubs defined in the block take precedence.

Please read the [documentation regarding stubs](Stubs) for more information.

Instantiating a Mock
--------------------

To use the mock in a test, use `mock` with the type name used in the definition.

```crystal
it "does something" do
  mock = mock(MyClass)
end
```

Like `def_mock`, `new_mock` can be used instead.

```crystal
it "does something" do
  mock = new_mock(MyClass)
end
```

Default stubs can be defined with key-value pairs (keyword arguments) when instantiating a mock.
This is similar to the default stubs when a mock is defined, but with some minor differences:

- The block syntax cannot be used.
- Stubs defined during initialization override any previously defined stubs.
- Memoized values (`let` and `subject`) can be used.

```crystal
abstract class MyClass
  abstract def answer : Int32
  abstract def answer(arg1, arg2) : Int32
end

mock MyClass, answer: 5 do
  def answer(arg1, arg2) : Int32
    arg1 + arg2
  end
end

let(answer) { 42 }

it "does something" do
  mock = mock(MyClass, answer: answer)
  expect(mock.answer).to eq(42)
  expect(mock.answer(1, 2)).to eq(3)
end
```

Mocks can also be instantiated and used within hooks and memoize (e.g. `let`) blocks.

### Instance Variables and Initializers

Some types rely on `initialize` to populate instance variables.
For instance:

```crystal
class MyClass
  def initialize(@value : Int32)
  end
end
```

`@value` is an integer that can't be nil and must be assigned during initialization.
For more complex types, this can become a problem.
The `mock` (`new_mock`) method cannot create mocks like this.
It relies on a parameterless `initialize` method.
To address this, define an `initialize` method in the `mock` body when defining the mock.
It should set the instance variables to a default ([null object](https://en.wikipedia.org/wiki/Null_object_pattern)) or harmless value.

```crystal
class MyClass
  def initialize(@value : Int32)
  end
end

mock MyClass do
  def initialize(@value : Int32 = 0) # Note the lack of `stub` here.
  end
end

it "can create a mock" do
  mock = mock(MyClass)
  expect(mock).to_not be_nil
end
```

Defining Behavior
-----------------

In addition to the methods already described, mocks can have stubs defined after they're instantiated.
One way this can be done is with the `allow` keyword.

```crystal
it "does something" do
  mock = mock(MyClass)
  allow(mock).to receive(:answer).and_return(42)
  expect(mock.answer).to eq(42)
end
```

More information can be found in the [stub documentation](Stubs).

Expecting Behavior
------------------

A usage of mocks may be to ensure the test system calls some methods on an object.
Take for instance:

```crystal
abstract class Target
  abstract def call(value) : Nil
end

class Emitter
  def initialize(@value : Int32)
  end

  def emit(target : Target)
    target.call(@value)
  end
end
```

A mock can be used to ensure `emit` invokes `call` on `target`.
Here's the initial code for the spec:

```crystal
describe Emitter do
  subject { Emitter.new(42) }

  describe "#emit" do
    it "invokes #call on the target" do
      # ...
    end
  end
end
```

First, define the mock.

```crystal
mock Target, call: nil
```

Then instantiate it.

```crystal
it "invokes #call on the target" do
  target = mock(Target)
end
```

and finally, call `emit` and verify that `target` received `call`.
This is done with the [`have_received` matcher](Stub-Expectations#have_received).

```crystal
it "invokes #call on the target" do
  target = mock(Target)
  subject.emit(target)
  expect(target).to have_received(:call)
end
```

In the snippet above, it is only being verified that `call` was received.
This doesn't specify how many times or the arguments it was called with.
Arguments can be checked by specifying the `with` modifier.

```crystal
it "invokes #call on the target" do
  target = mock(Target)
  subject.emit(target)
  expect(target).to have_received(:call).with(42)
end
```

Please see the [`have_received` matcher documentation](Stub-Expectations#have_received) for more information.

### Expect-Receive Syntax

There's a short-hand syntax that can merge `allow` and `expect` together.
For instance, with the following code:

```crystal
it "does something" do
  mock = mock(MyClass)
  allow(mock).to receive(:answer).and_return(42) # Merge this line...
  mock.answer
  expect(mock).to have_received(:answer) # and this line.
end
```

This can be reduced to:

```crystal
it "does something" do
  mock = mock(MyClass)
  expect(mock).to receive(:answer).and_return(42)
  mock.answer
end
```

This "expect-receive" syntax will define a stub on the mock and expect it to be called eventually.

Class Mocks
-----------

Sometimes it's necessary to access the class methods of a mock.
For instance, when testing a method that relies on the class methods.

```crystal
def call_class_method(klass : MyClass.class)
  klass.something
end
```

An instance of a mock cannot be passed to this method.
But a class mock can.
To retrieve a class mock, use `class_mock` instead of `mock` (or `new_mock`) when instantiating the mock.

```crystal
klass = class_mock(MyClass)
```

`class_mock` returns the type of the referenced mock.
The following is true: `class_mock(MyClass) == new_mock(MyClass).class`

Class stubs can have stubs defined on them, just like normal mocks.

```crystal
class MyClass
  def self.something
    0
  end
end

mock MyClass do
  # Define class methods with `self.` prefix.
  stub def self.something
    42
  end
end

it "does something" do
  # Default stubs can be defined with key-value pairs (keyword arguments).
  mock = class_mock(MyClass, something: 3)
  expect(mock.something).to eq(3)

  # Stubs can be changed with `allow`.
  allow(mock).to receive(:something).and_return(5)
  expect(mock.something).to eq(5)

  # Even the expect-receive syntax works.
  expect(mock).to receive(:something).and_return(7)
  mock.something
end
```

Injecting Mocks
---------------

Mock (and stub) functionality can be "injected" into existing types.
This may be necessary when a specific type is required (not a sub-class).
Two examples of when this could be used are:

1. Testing with a concrete struct (structs cannot be extended unless they're abstract).
2. Testing calls to a type outside the boundaries of the shard or application that can't be changed (standard library or another shard).

Warning: This approach is *not recommended*.
Injecting mock functionality into a type alters its behavior.
The may behave different between test and non-test code.
Regular mocks and doubles should be used whenever possible.
Especially avoid using this on foundational Crystal types such as String, Int32, and Array.
It may cause unexpected behavior and stack overflows.

To add mocking to an existing type, use `inject_mock`.

```crystal
struct MyStruct
  def something
    42
  end
end

inject_mock MyStruct
```

`inject_mock` works the same as defining a mock with `mock` (`def_mock`).
It accepts the same arguments - the type name, any default stubs as keyword arguments, and a block for default stubs.

```crystal
struct MyStruct
  def something
    42
  end

  def something_else(arg1, arg2)
    "#{arg1} #{arg2}"
  end
end

inject_mock MyStruct, something: 5 do
  stub def something_else(arg1, arg2)
    "foo bar"
  end
end
```

Instantiating a type like this should still be done with the `mock` (`new_mock`) method.
However, this isn't required and isn't always possible.
Instantiating the type normally (via `new` or other initializers) will produce an instance with mock and stub features.
Keep in mind that the mock will revert to the default stubs between tests.
In other words, the code defined in `inject_mock` is used everywhere, not just for the test context.

```crystal
specify "creating a mocked type without `mock`" do
  inst = MyStruct.new
  expect(inst).to receive(:something).and_return(7)
  inst.something
end

it "reverts to default stub for other examples" do
  inst = mock(MyStruct)
  expect(inst.something).to eq(5) # Default stub used instead of original behavior.
end
```

After creating the mock, it behaves the same as normal mocks.
`allow`, `receive`, `expect`, and `have_received` can all be used as expected.