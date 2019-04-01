Yield matchers currently aren't implemented. Sorry about that!

Ideally, they would be implemented just like [RSpec's yield matchers](https://relishapp.com/rspec/rspec-expectations/v/3-8/docs/built-in-matchers/yield-matchers). Something along the lines of:

```crystal
expect { |b| yielding_method(&b) }.to yield_value("foo")
```

But with Crystal's typing requirements, this may not be possible. :frowning: