The comparison matchers check if values relative to one another.
For instance: less than, greater than, or within a range.

[be_lt](#be_lt) | [be_le](#be_le) | [be_gt](#be_gt) | [be_ge](#be_ge) | [be_within](#be_within) | [be_close](#be_close) | [be_between](#be_between)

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

## be_within

Checks whether some value is within a delta of some value.
The `#includes?` method is used for this check.

### Syntax

The `.of` suffix must be used in this scenario,
otherwise the [alternate version](Collection-Matchers#be_within) for collections is used.

```crystal
be_within(DELTA).of(CENTER)
```

where `DELTA` is how much the value can vary from `CENTER`.
This is effectively the same as doing:

```crystal
be_between(CENTER - DELTA, CENTER + DELTA)
```

The exclusivity modifiers are also available for this syntax.

```crystal
be_within(DELTA).of(CENTER).inclusive
be_within(DELTA).of(CENTER).exclusive
```

### Examples

```crystal
expect(pi_estimate).to be_within(0.0001).of(3.1415)
```

## be_close

Checks if a value is within a tolerable range of what is expected.
This is functionally identical to the [be_within](#be_within) matcher.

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

## be_between

Checks whether some value is within a range of values.
The `#includes?` method is used for this check.

### Syntax

```crystal
be_between(MIN, MAX)
```

`MIN` and `MAX` are lower and upper bounds.
The range is *inclusive* by default.

Additonally, an exclusivity modifier can be added to the matcher.
This is done by simply adding `.inclusive` or `.exclusive` to the end.

```crystal
be_between(MIN, MAX).inclusive
be_between(MIN, MAX).exclusive
```

### Examples

```crystal
expect(Random.rand(10)).to be_between(0, 10)  # true
expect(Random.rand(10)).to be_between(10, 20) # false
```

Using exclusivity modifiers:

```crystal
expect(Random.rand(10)).to be_between(0, 10).exclusive # true
expect(10).to be_between(0, 10).exclusive              # false
expect(10).to be_between(0, 10).inclusive              # true
```