Predicate matchers can be used on objects that provide predicate methods.
Methods like `#empty?`, `#nil?`, `#blank?`, and `#friday?` are examples of predicate methods.
They are methods that end in a question mark and return a boolean.

There is no explicit keyword or matcher for these.
Instead, they are generated using macros.

For instance:

```crystal
expect("").to be_blank # Checks String#blank?
```

There is no `be_blank` matcher.
But one was generated to inspect the `blank?` predicate method.

To use predicate matchers,
prepend the name of the predicate method with `be_` and drop the question mark at the end.
That's it!

```crystal
expect("foobar").to be_ascii_only # String#ascii_only?
expect(Time.parse_local("2019-03-29", "%F")).to be_friday # Time#friday?
```