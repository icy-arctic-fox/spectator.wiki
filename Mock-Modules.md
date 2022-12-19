Mocking modules behaves similarly to [class mocks](Mocks).
Being familiar with their behavior may help with understanding mock modules.
Modules can be mocked and utilized in multiple ways.
The first is by creating a mock of a module that mimics the original functionality.
The second is by creating an instance that includes the mock module.
Lastly, a module can have mock functionality [injected](Injecting-Mocks).
Each use case is described below.

**Note:** This documentation describes the syntax introduced in Spectator v0.11

Defining a Mock
---------------

Mocks must be defined outside of a test before they can be instantiated.
This can be done by using the `mock` keyword.
It takes at least one argument - the type to be mocked.

```crystal
module MyModule
  def something
    # ...
  end
end

describe "#something" do
  # Define a mock for MyModule.
  mock MyClass

  it "does something" do
    # Use mock here.
  end
end
```

To make it clearer, `def_mock` can be used instead of `mock` to define a mock.

```crystal
def_mock MyModule
```

Referencing a Mock Module
-------------------------

One use case for a mock module is when another module can used in its place.
This alternate module is the mocked type.
It can call the original module's methods or use stubs.
The methods must be class methods (i.e. prefixed with `self.`).
All class methods in the original mock are stubbable.
Using a module like this is similar to passing a class to a method.

```crystal
module MyFileUtils
  def self.rm_rf(path)
    # ...
  end
end
```

Use the `mock` (or `def_mock`) macro to define a mocked type.
This _must be_ defined outside of a test case (`it` block).
The mocked module can then be used with `class_mock` in test code.

```crystal
mock MyFileUtils

it "deletes all of my files" do
  utils = class_mock(MyFileUtils)
  allow(utils).to receive(:rm_rf)
  utils.rm_rf("/")
  expect(utils).to have_received(:rm_rf).with("/")
end
```

**Note:** `extend self` does not expose the methods as class methods in macros.
Spectator is unable to see these methods.
Use the `self.` prefix or define default stubs for the methods.

```crystal
module MyFileUtils
  extend self

  def rm_rf(path)
    # ...
  end
end

mock(MyFileUtils) do
  # Define a default stub for the method.
  stub def self.rm_rf(path)
    # ...
  end
end
```

### Method Inheritance

The mock will inherit every method from the original type (and its ancestors).
The methods will have additional logic to handle stubbing.
Unlike [doubles](Doubles), mocks will not handle any and all method calls.
Mocks will only handle method calls for methods defined in the original type.
Attempts to call a method that doesn't exist will produce a compile-time error.

```crystal
module MyFileUtils
  def self.rm_rf(path)
  end
end

mock MyFileUtils

it "does something" do
  mock = mock(MyFileUtils)
  mock.undefined # Compiler error, #undefined doesn't exist in MyFileUtils.
  mock.rm_rf     # Compiler error, #rm_rf takes an argument.
end
```

Using a Type that Includes a Mocked Module
------------------------------------------

One of the main features of modules is their ability to be included.
This use case is for testing a module's inclusion in another type.
For instance, testing [`Enumerable`](https://crystal-lang.org/api/latest/Enumerable.html).

The process of defining the mock is the same as before.
Use `mock` or `def_mock` to define a mocked variant of the module.
Then use `mock` or `new_mock` to instantiate a class that includes the mocked module.

```crystal
module Runnable
  def run
    # ...
  end
end

mock Runnable

specify do
  runnable = mock(Runnable) # or new_mock(Runnable)
  runnable.run
end
```

Sometimes a module will have abstract methods that must be implemented by the including type.
These abstract methods can have a default stub defined when calling `mock`, `def_mock`, or `new_mock`.
Default stubs can be provided as key-value pairs or as a `stub def` passed to the macro in a block.

```crystal
module Runnable
  abstract def command

  def run_one
    "Running #{command}"
  end
end

mock Runnable, command: "ls -l"

specify do
  runnable = mock(Runnable)
  runnable.run_one # => "Running ls -l"
  runnable = mock(Runnable, command: "echo foo")
  runnable.run_one # => "Running echo foo"
end
```

The block syntax allows for lazily-evaluated responses and more complex expressions.

```crystal
module Runnable
  abstract def command : String

  def run_one
    "Running #{command}"
  end
end

mock Runnable do
  stub def command
    "ls -l"
  end
end

specify do
  runnable = mock(Runnable)
  runnable.run_one # => "Running ls -l"
  runnable = mock(Runnable, command: "echo foo")
  runnable.run_one # => "Running echo foo"
end
```

If an abstract method is called and it hasn't been implemented using one these methods or a stub, an `UnexpectedMessage` error is raised.

A limitation of abstract methods is that the return type must be specified.
It either needs to be defined as a type restriction in the original abstract type, or in the mock.

Injecting Mocks into a Module
-----------------------------

Mock (and stub) functionality can be "injected" into existing types.
This may be necessary when a module usage is hard-coded or unable to be substituted with a mock.
Two examples of when this could be used are:

1. Testing a type's usage of a module.
2. Testing calls to a type outside the boundaries of the shard or application that can't be changed (standard library or another shard).

Warning: This approach is *not recommended*.
Injecting mock functionality into a type alters its behavior.
It may behave differently between test and non-test code.
Regular mocks and doubles should be used whenever possible.

To add mocking to an existing module, use `inject_mock`.

```crystal
module MyFileUtils
  def self.rm_rf(path)
    # ...
  end
end

inject_mock MyFileUtils
```

`inject_mock` works the same as defining a mock with `mock` (`def_mock`).
It accepts the same arguments - the type name, any default stubs as keyword arguments, and a block for default stubs.

```crystal
module MyFileUtils
  def self.rm_rf(path)
    # ...
  end
end

inject_mock MyFileUtils do
  stub def self.rm_rf(path)
    "Simulating deletion of #{path}"
    nil
  end
end
```

After creating the mock, it behaves the same as normal mocks.
`allow`, `receive`, `expect`, and `have_received` can all be used as expected.
Calling `mock`, `new_mock`, or `class_mock` is unnecessary.