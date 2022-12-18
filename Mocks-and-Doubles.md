Spectator supports two types of mocking - mocks and doubles.
Mocks extend existing types and provide the ability to modify behavior for testing.
Doubles are stand-ins for real types where duck-typing can be used.
As a rule of thumb, use doubles wherever possible and mocks when there is a type restriction.

**Note:** This documentation describes the syntax introduced in Spectator v0.11.

**Note:** Because Crystal's type system is different than Ruby's,
it is not possible to have the exact same syntax as RSpec for mocks and doubles.
However, the syntax remains the same wherever possible.

RSpec has a lot of different types for doubles (normal double, verifying double, instance double, class double, null object, etc.).
Spectator has condensed most of the functionality into just two types: Mock and Double.

This page serves as an introduction to mock and doubles.
For detailed information, please see the following docs:

- [Doubles](Doubles)
- [Mocks](Mocks)
- [Stubs](Stubs)
- [Expectations](Stub-Expectations)
- [Null objects](Null-Objects)
- [Anonymous Doubles](Anonymous-Doubles)
- [Mock Modules](Mock-Modules)
- [Injecting Mocks](Injecting-Mocks)

Overview
--------

Before a mock or double can be used, it must be defined *outside* of a test.
Then it can be initialized inside of a test.

```crystal
Spectator.describe "Doubles" do
  double :my_double do
    stub def answer
      42
    end
  end

  specify "the answer to everything" do
    dbl = double(:my_double)
    expect(dbl.answer).to eq(42)
  end
end
```

And similarly for mocks:

```crystal
class MyType
  def answer
    123
  end
end

Spectator.describe "Mocks" do
  mock MyType do
    stub def answer
      42
    end
  end

  specify "the answer to everything" do
    m = mock(MyType)
    expect(m.answer).to eq(42)
  end
end
```

Stubs are used to specify the behavior.
They can return a value, run a block of code, throw exceptions, and more.
Specifying a stub in the the mock or double definition will make it the default behavior, though this is not required.
The implementation can be defined (and changed) in the test.

```crystal
Spectator.describe "Double Stub" do
  double :my_double do
    stub def answer # Default stub.
      123
    end
  end

  specify "the answer to everything" do
    dbl = double(:my_double)
    allow(dbl).to receive(:answer).and_return(42) # Change the behavior of the method.
    expect(dbl.answer).to eq(42)
  end
end
```

Doubles will respond to any and all method calls.
But by default, an `UnexpectedMessage` error will occur if a call is made to a method that didn't have a stub.
On the other hand, mocks will only respond to methods defined in the real type.
A compiler error will occur when attempting to call a method on a mock that was not implemented in the original.