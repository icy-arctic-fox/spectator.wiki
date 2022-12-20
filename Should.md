By default, Spectator uses the `expect` syntax.
This matches the [recommended practice](http://www.betterspecs.org/#expect)
[for RSpec](https://github.com/rspec/rspec-expectations/blob/master/Should.md) to use `expect` over `should`.
However, if you still want to use the `should` syntax,
especially since it is the default for Crystal's built-in spec,
you can enable it by adding one line to your `spec_helper.cr` file.

Simply add the following:

```crystal
require "spectator/should"
```

This will enable the should syntax.
All objects will have the `.should` and `.should_not` methods attached to them.
Additionally, procs have a special variation applied so that they work as expected.

```crystal
# These are identical:
expect("foo").to match(/foo/)
"foo".should match(/foo/)

# and so are these:
expect { raise "oops" }.to raise_error(/oops/)
->{ raise "oops" }.should raise_error(/oops/)
```

Please note that some niceties of Spectator aren't available with the should syntax.
The primary being [expression labels](Expression-Labels).

## Type Casting

The actual value can be cast when using specific matchers.
This can strip types from a union if the expectation is satisfied.

```crystal
value = 42.as(Int32 | String | Symbol)
typeof(value) # => (Int32 | String | Symbol)
integer = value.should be_a(Int32) # Reduces the type of `integer` to just `Int32`.
typeof(integer) # => Int32

integer = value.should_not be_a(String) # Strips `String` from the type.
typeof(integer) # => (Int32 | Symbol)

value = 42.as(Int32?)
typeof(value) # => (Int32 | Nil)
integer = value.should_not be_nil # Strips nil from the type.
typeof(integer) # => Int32
```