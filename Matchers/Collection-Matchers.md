These matchers operate on a collection of values.
Typically this is an `Array`, `Tuple`, `Hash` or similar type.

[contain](#contain) | [have](#have) | [contain_exactly](#contain_exactly) | [match_array](#match_array) | [start_with](#start_with) | [end_with](#end_with) | [be_empty](#be_empty) | [have_key](#have_key) | [have_value](#have_value) | [be_within](#be_within) | [all](#all) | [all_satisfy](#all_satisfy)

## contain

Checks that some collection contains a specific value or values.
The `#includes?` method is used for this check.

### Syntax

Any compatible element type can be searched for.

```crystal
contain(ELEMENT)
```

Multiple items can be searched for by simply adding more arguments.

```crystal
contain(ITEM_1, ITEM_2, ITEM_3, ..., ITEM_N)
```

### Examples

Enumerable types check whether an item is in it.

```crystal
expect(%i[a b c]).to contain(:a) # true
expect([1, 2, 3]).to contain(5)  # false
expect({1, "foo"}).to contain(1) # true
```

And searching for multiple items to exist:

```crystal
expect(%i[a b c]).to contain(:a, :b)          # true
expect([1, 2, 3]).to contain(4, 5)            # false
expect({1, "foo", :bar}).to contain(1, :bar)  # true
```

## have

Checks whether a collection contains an item that satisfies some criteria.
The `===` operator is used for this check.
This allows for things like regular expressions, types, and plain values to be used for comparison.

### Syntax

```crystal
have(ITEM)
```

where `ITEM` is the thing to search for.

Multiple items can be searched for by adding arguments.

```crystal
have(ITEM_1, ITEM_2, ... ITEM_N)
```

### Examples

```crystal
expect([1, 2, 3]).to have(2)       # true
expect(%i[a b c]).to have(Symbol)  # true
expect(%w(foo bar)).to have(/foo/) # true
expect([1, 2, 3]).to have(4)       # false
expect(%w(foo bar)).to have(/baz/) # false
```

And with multiple arguments, all must be true.

```crystal
expect([1, 2, 3]).to have(1, 2)            # true
expect({:a, 'b', 3}).to have(Symbol, Char) # true
expect(%w(foo bar)).to have(/bar/, /baz/)  # false
expect(%i[a b c]).to have(:a, Int32)       # false
```

## contain_exactly

### Syntax

### Examples

## match_array

### Syntax

### Examples

## start_with

### Syntax

### Examples

## end_with

### Syntax

### Examples

## be_empty

### Syntax

### Examples

## have_key

### Syntax

### Examples

## have_value

### Syntax

### Examples

## be_within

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

## all

### Syntax

### Examples

## all_satisfy

### Syntax

### Examples
