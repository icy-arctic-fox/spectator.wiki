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