Spectator supports two types of mocking - mocks and doubles.
Mocks allow changing the behavior of existing types.
Doubles create a new type, which isolates the system being tested.
As a rule of thumb, use doubles wherever possible and mocks when there is a type restriction.

**Note:** Because Crystal's type system is different than Ruby's,
it is not possible to have the exact same syntax as RSpec for mocks and doubles.
However, the syntax remains the same wherever possible.

RSpec has a lot of different types for doubles (normal double, verifying double, instance double, class double, null object, etc.).
Spectator has condensed most of the functionality into just two types: Mock and Double.

For detailed information about each type, please see their respective docs:

- [Mocks](Mocks)
- [Doubles](Doubles)

Additional docs:

- [Stubs](Stubs)
- [Expectations](Stub Expectations)
- [Anonymous Doubles](Anonymous Doubles)
- [Verifying Doubles](Verifying Doubles)
- [Null objects](Null Objects)
- [Spies](Spies)

Overview
--------

Before a mock or double can be used, it must be defined *outside* a test.
Then it can be initialized inside of a test.

```crystal
Spectator.describe "Doubles" do
  double :my_double do
    stub answer { 42 }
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
    stub answer { 42 }
  end

  specify "the answer to everything" do
    m = MyType.new
    expect(m.answer).to eq(42)
  end
end
```

Stubs are used to specify the behavior and return value of a method.
Specifying a stub in the the mock or double definition will make it the default behavior.
It is optional to provide a default implementation.
The implementation can be defined (and changed) in the test, but the method must be defined with a stub.

```crystal
Spectator.describe "Mocks and doubles" do
  double :my_double do
    stub answer : Int32 # Return type required, otherwise nil is assumed.
  end

  specify "the answer to everything" do
    dbl = double(:my_double)
    allow(dbl).to receive(:answer).and_return(42)
    expect(dbl.answer).to eq(42)
  end
end
```

**Note:** It is important to remember to stub all methods of a mock that are used.
Not doing so may produce unexpected results since the original method will be called.
For instance, the following does not work:

```crystal
class MyType
  def answer
    123
  end
end

Spectator.describe "Mocks" do
  mock MyType do; end

  specify "the answer to everything" do
    m = MyType.new
    allow(m).to receive(:answer).and_return(42)
    expect(m.answer).to eq(42) # Fails - m.answer is 123
  end
end
```