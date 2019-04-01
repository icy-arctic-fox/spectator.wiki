These are matchers that don't fit into the other categories.
They're typically oddballs, but can save some overhead for some tests.

[have_attributes](#have_attributes)

## have_attributes

Checks that an object's values satisfy some criteria.
Multiple attributes and methods can be tested in one go.
The `===` operator is used on the values.

### Syntax

```crystal
have_attributes(NAME: CRITERIA, ...)
```

where the arguments are key-value pairs.
Each key is the name of an attribute or method to check.
Each value is what is expected to be returned by the attribute or method.

### Examples

This can be used to test multiple values at once.

```crystal
expect("foo").to have_attributes(upcase: "FOO", size: 3)
```

And is useful for reducing code when testing initializers and record types.

```crystal
record Person, first_name : String, last_name : String
# ...
person = Person.new("Bob", "Ross")
expect(person).to have_attributes(first_name: "Bob", last_name: "Ross")
```

Leveraging case-equality:

```crystal
expect(person).to have_attributes(first_name: String, last_name: /Ross/i)
```