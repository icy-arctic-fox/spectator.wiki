Doubles are used as stand-in objects.
They provide a way to isolate components from each other in tests.
In general, doubles must be defined outside a test before they can be used.
To define a double, use the `double` keyword, provide a name, and a block.

```crystal
double :my_double do
  # Stubs go here.
end
```

Then to use the double in a test, call `double()` with the name of the double to use.

```crystal
dbl = double(:my_double)
```

The methods that a double exposes must be defined ahead of time in the `double` block.
This is done by using [stubs](Stubs).
Be sure to read the documentation on [stubs](Stubs) for information on how to use them.