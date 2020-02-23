Equality matchers deal with testing whether two things are the same.
Equality can be checked in multiple ways, hence why Crystal has multiple equality methods.

[eq](#eq) | [ne](#ne) | [be](#be) | [be ==](#be-) | [be !=](#be--1) | [match](#match)

## eq

Tests whether some value equals another.
The `==` operator is used for this check.

### Syntax

```crystal
eq(EXPECTED)
```

where `EXPECTED` is the desired value.

### Examples

```crystal
actual = "foo"
expect(actual).to eq("foo") # true
expect(actual).to eq("bar") # false
expect(2 + 2).to_not eq(5)  # true
```

## ne

Tests whether some value is different from another.
The `!=` operator is used for this check.

### Syntax

```crystal
ne(NOT_EXPECTED)
```

where `NOT_EXPECTED` is the undesired value.

### Examples

```crystal
actual = "foo"
expect(actual).to ne("bar") # true
expect(actual).to ne("foo") # false
```

## be

Tests whether two things reference the same object.
The `Reference#same?` method is used for this check when comparing instances of classes.
For value types (structs and primitives), the values are compared only if the types are the same.

### Syntax

```crystal
be(EXPECTED)
```

where `EXPECTED` is the desired reference.

### Examples

```crystal
arr = [1, 2, 3]
expect(arr).to be(arr) # true
expect(arr.dup).to_not be(arr) # true

value = 42
expect(value).to be(42)
```

## be ==

Tests whether some value equals another.
The `==` operator is used for this check.
This matcher is functionally equivalent to `eq`.
It exists as alternative phrasing for a test.
However, the `eq` matcher is recommended over this one
because this one can't capture the "expression label."
See [Expression Labels](Expression-Labels) for details.

### Syntax

```crystal
be == EXPECTED
```

where `EXPECTED` is the desired value.

### Examples

```crystal
expect(1 + 2).to be == 3     # true
expect("foo").to be == "bar" # false
```

## be !=

Tests whether some value is different from another.
The `!=` operator is used for this check.
This matcher is functionally equivalent to `ne`.
It exists as alternative phrasing for a test.
However, the `ne` matcher is recommended over this one
because this one can't capture the "expression label."
See [Expression Labels](Expression-Labels) for details.

### Syntax

```crystal
be != NOT_EXPECTED
```

where `NOT_EXPECTED` is the undesired value.

### Examples

```crystal
expect(2 + 2).to be != 4     # false
expect("foo").to be != "bar" # true
```

## match

Tests whether a value is semantically equals another.
The `===` operator is used for this check.
This can test the behavior of a "when" condition in a case block.

### Syntax

```crystal
match(EXPECTED)
```

where `EXPECTED` is the desired "thing."

### Examples

```crystal
tuple = {1, "foo"}
expect(tuple).to match({Int32, String}) # true
```

There are other possible usages,
but these have other recommended matchers.

```crystal
expect("foo").to match("foo")
expect("foo").to eq("foo") # recommended

expect(5).to match(Int32)
expect(5).to be_a(Int32) # recommended
```