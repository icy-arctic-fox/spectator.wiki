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

### Syntax

### Examples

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
