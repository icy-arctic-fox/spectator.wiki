The comparison matchers check if values relative to one another.
For instance: less than, greater than, or within a range.

[be_lt](#be_lt) | [be_le](#be_le) | [be_gt](#be_gt) | [be_ge](#be_ge) | [be_within (enumerable)](#be_within-enumerable) | [be_within (range)](#be_within-range) | [be_close](#be_close)

## be_lt

Checks if a value is less than some other value.
The `<` operator is used for this check.

### Syntax

```crystal
be_lt(EXPECTED)
be < EXPECTED
```

where `EXPECTED` is what the test value should be less than.

There is an alternative syntax - `be < EXPECTED`.
However, the `be_lt(EXPECTED)` syntax is recommended for cases when `EXPECTED` isn't a literal value,
because of [expression labels](Expression-Labels).

### Examples

```crystal
expect(5 - 1).to be_lt(5) # true
expect(5 + 1).to be_lt(5) # false
```

## be_le

Checks if a value is less than or equal to some other value.
The `<=` operator is used for this check.

### Syntax

```crystal
be_le(EXPECTED)
be <= EXPECTED
```

where `EXPECTED` is what the test value should be less than or equal to.

There is an alternative syntax - `be <= EXPECTED`.
However, the `be_le(EXPECTED)` syntax is recommended for cases when `EXPECTED` isn't a literal value,
because of [expression labels](Expression-Labels).

### Examples

```crystal
expect(5 - 1).to be_le(5) # true
expect(5 + 1).to be_le(5) # false
```

## be_gt

Checks if a value is greater than some other value.
The `>` operator is used for this check.

### Syntax

```crystal
be_gt(EXPECTED)
be > EXPECTED
```

where `EXPECTED` is what the test value should be greater than.

There is an alternative syntax - `be > EXPECTED`.
However, the `be_gt(EXPECTED)` syntax is recommended for cases when `EXPECTED` isn't a literal value,
because of [expression labels](Expression-Labels).

### Examples

```crystal
expect(5 + 1).to be_gt(5) # true
expect(5 - 1).to be_gt(5) # false
```

## be_ge

Checks if a value is greater than or equal to some other value.
The `>=` operator is used for this check.

### Syntax

```crystal
be_ge(EXPECTED)
be >= EXPECTED
```

where `EXPECTED` is what the test value should be greater than or equal to.

There is an alternative syntax - `be >= EXPECTED`.
However, the `be_ge(EXPECTED)` syntax is recommended for cases when `EXPECTED` isn't a literal value,
because of [expression labels](Expression-Labels).

### Examples

```crystal
expect(5 + 1).to be_ge(5) # true
expect(5 - 1).to be_ge(5) # false
```

## be_within (enumerable)

Checks whether a value is within an enumerable collection.
The `#includes?` method is used for this check.

### Syntax

```crystal
be_within(COLLECTION)
```

where `COLLECTION` is an enumerable collection,
or instance that responds to the `#includes?` method.

### Examples

```crystal
collection = %i[a b c]
expect(:a).to be_within(collection) # true
expect(:z).to be_within(collection) # false
```

## be_within (range)

Checks whether some value is within a range of values.
The `#includes?` method is used for this check.

### Syntax

There are numerous ways to use this matcher.
To start, here are the basic syntaxes:

```crystal
be_within(RANGE)
be_within(MIN, MAX)
```

`RANGE` is a Crystal `Range` instance or literal.
`MIN` and `MAX` are lower and upper bounds.
When the latter syntax is used, the range is *inclusive* by default.

Additonally, an exclusivity modifier can be added to the matcher.
This is done by simply adding `.inclusive` or `.exclusive` to the end.

```crystal
be_within(RANGE).inclusive
be_within(MIN, MAX).inclusive
be_within(RANGE).exclusive
be_within(MIN, MAX).exclusive
```

When `RANGE` is a `Range` instance or literal, and the modifier is used, the original range is overridden.
For instance:

```crystal
be_within(0..10).exclusive # is the same as:
be_within(0...10)

be_within(0...10).inclusive # is the same as:
be_within(0..10)
```

The last syntax deals with deltas.

```crystal
be_within(DELTA).of(CENTER)
```

where `DELTA` is how much the value can vary from `CENTER`.
This is effectively the same as doing:

```crystal
be_within(CENTER - DELTA, CENTER + DELTA)
```

The exclusivity modifiers are also available for this syntax.

```crystal
be_within(DELTA).of(CENTER).inclusive
be_within(DELTA).of(CENTER).exclusive
```

### Examples

Using ranges:

```crystal
expect(5).to be_within(0..10)   # true
expect(42).to be_within(0...10) # false
```

Using min and max:

```crystal
expect(Random.rand(10)).to be_within(0, 10)  # true
expect(Random.rand(10)).to be_within(10, 20) # false
```

Using exclusivity modifiers:

```crystal
expect(Random.rand(10)).to be_within(0, 10).exclusive # true
expect(10).to be_within(0, 10).exclusive              # false
expect(10).to be_within(0, 10).inclusive              # true
```

The delta form is useful for floating-point numbers.

```crystal
expect(pi_estimate).to be_within(0.0001).of(3.1415)
```

## be_close

Checks if a value is within a tolerable range of what is expected.
This is functionally identical to the [be_within](#be_within-range) matcher.

### Syntax

The syntax matches Crystal's default Spec.

```crystal
be_close(EXPECTED, DELTA)
```

where `EXPECTED` is the desired value
and `DELTA` is the amount the value can vary.

### Examples

```crystal
expect(pi_estimate).to be_close(3.1415, 0.0001)
```