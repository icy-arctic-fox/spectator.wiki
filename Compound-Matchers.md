Compound matchers are currently not implemented in Spectator.
Sorry about that!

Compound matchers allow chaining of multiple matchers together using `and` and `or`.
It would look something like [RSpec's compound matchers](https://relishapp.com/rspec/rspec-expectations/v/3-8/docs/compound-expectations).

```crystal
expect("foobar").to start_with("foo").and end_with("bar")
```