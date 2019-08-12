These are matchers that don't fit into the other categories.
They're typically oddballs, but can save some overhead for some tests.

[have_attributes](#have_attributes) | [change](#change)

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

## change

Checks whether some expression changes after running some block of code.

### Syntax

```crystal
change { EXPRESSION }
```

`EXPRESSION` is any Crystal expression to lazily evaluate before and after an action.
A block should be given for the expected thing to test.
That block is evaluated after the expression is retrieved the first time and before the expression is retrieved the second time.
The block is always evaluated.

```crystal
expect { ACTION }.to change { EXPRESSION }
```

There are various modifiers available for this matcher.
They are:

```crystal
change { }.to(AFTER)
change { }.from(BEFORE)
change { }.from(BEFORE).to(AFTER)
change { }.by(AMOUNT)
change { }.to(AFTER).by(AMOUNT)
change { }.from(BEFORE).by(AMOUNT)
change { }.by_at_least(MINIMUM)
change { }.by_at_most(MAXIMUM)
```

And negation is supported with some of them.

```crystal
expect { }.to_not change { }.from(BEFORE)
expect { }.to_not change { }.from(BEFORE).to(AFTER)
expect { }.to_not change { }.to(AFTER).by(AMOUNT)
expect { }.to_not change { }.from(BEFORE).by(AMOUNT)
```

### Examples

```crystal
i = 0
expect { i += 1 }.to change { i }       # true
expect { i += 1 }.to change { i }.by(1) # true

i = 0
expect { i += 1 }.to change { i }.by(2) # false

i = 0
expect { i += 1 }.to change { i }.from(0).to(1) # true
```

```crystal
i = 0
p = ->do
  raise "Oops"
  i += 1
rescue
end

expect { p.call }.to_not change { i } # true
```

The block short-hand syntax can also be used.
It will attach to the [`subject`](https://gitlab.com/arctic-fox/spectator/wikis/Subject#subject).

```crystal
subject { [1, 2, 3] }

it "changes the size" do
  expect { subject << 4 }.to change(&.size).by(1)
end
```