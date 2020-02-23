Mocks replace existing functionality of a type.
They should be used only when a [double](Doubles) cannot be used.
Somes places where mocks must be used are:

- Type restrictions on method arguments.
- Class variables.

A mocked type must be defined before the type's behavior can be changed.
Additionally, all methods that will be changed (or "intercepted") must be stubbed.
To do this, define a `mock` block containing all of the methods that are used.

```crystal
mock MyType do
  stub my_method
end
```

The return type can be omitted from the stub, since it can be inferred from the original.
For more details on how to use stubs, see [Stubs](Stubs).

The inside a test, create an instance of the type like normal.
Stubbed methods can have their functionality changed within the test.

A complete example:

```crystal
class Phonebook
  def find(name)
    # Some expensive lookup call.
    "+18005554321"
  end
end

class Resolver
  def initialize(@phonebook : Phonebook)
  end

  def find(name)
    @phonebook.find(name)
  end
end

Spectator.describe Resolver do
  mock Phonebook do
    stub find(name)
  end

  describe "#find" do
    it "can find number" do
      pb = Phonebook.new
      allow(pb).to receive(find).and_return("+18005551234")
      resolver = Resolver.new(pb)
      expect(resolver.find("Bob")).to eq("+18005551234")
    end
  end
end
```