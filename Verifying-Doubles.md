Verifying doubles are used to check that the real type a double is standing in for behaves like the double.
We can mock and stub all we want, but it's worthless if the real object doesn't behave like the double we've been testing against.
This is where verifying doubles can be used.

Verifying doubles are defined exactly the same as normal doubles, but their name is the type name they're based on.
For instance:

```crystal
class MyType
  def to_s
    "foobar"
  end
end

double MyType do
  stub to_s : String
end

it "converts to a string" do
  dbl = double(MyType)
  allow(dbl).to receive(:to_s).and_return("42")
  expect(dbl.to_s).to eq("42")
end
```

If a method is stubbed that doesn't exist in the real type, an error will be raised.

```crystal
class MyType
  def to_s
    "foobar"
  end
end

double MyType do
  stub to_i : Int
end

it "converts to an integer" do
  dbl = double(MyType)
  allow(dbl).to receive(:to_i).and_return(42)
  expect(dbl.to_s).to eq(42)
end
```

Raises:

```
Error: Double(SpectatorTest::Context__temp_33::MyType) received unexpected message to_i - SpectatorTest::Context__temp_33::MyType does not respond to #to_i
```

**Note:** Verifying doubles currently does not check ancestors.
That is, stubbing a method on an super class does cannot be verified.