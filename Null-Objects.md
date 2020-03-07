Null objects are a double that returns itself for undefined methods.
Typically when undefined methods are called, an error is raised at runtime.
It can be advantageous to use a null object when there's method chains.

To get a null double, call `.as_null_object` on the original double.

```crystal
dbl = double(:my_double).as_null_object
expect(dbl.some_undefined_method).to be(dbl)
```

And for method chaining:

```crystal
dbl = double(:my_double).as_null_object
expect(dbl.foo.bar.baz).to be(dbl)
```