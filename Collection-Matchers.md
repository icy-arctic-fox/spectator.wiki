These matchers operate on a collection of values.
Typically this is an `Array`, `Tuple`, `Hash` or similar type.

[contain](#contain) | [contain_elements](#contain_elements) | [have](#have) | [have_elements](#have_elements) | [contain_exactly](#contain_exactly) | [match_array](#match_array) | [start_with](#start_with) | [end_with](#end_with) | [be_empty](#be_empty) | [have_key](#have_key) | [have_value](#have_value) | [be_within](#be_within) | [all](#all)

## contain

Checks that some collection contains a specific value or values.
The `#includes?` method is used for this check.

### Syntax

Any compatible element type can be searched for.

```crystal
contain(ITEM)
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

## contain_elements

Checks that some collection contains a set of specific values.
The `#includes?` method is used for this check.
This matcher behaves the same as [contain](#contain), but takes an array as an argument.

### Syntax

Any compatible element type can be searched for.

```crystal
contain_elements([ITEM_1, ITEM_2, ITEM_3, ..., ITEM_N])
```

### Examples

Enumerable types check whether an item is in it.

```crystal
expect(%i[a b c]).to contain_elements([:a, :b])          # true
expect([1, 2, 3]).to contain_elements([4, 5])            # false
expect({1, "foo", :bar}).to contain_elements([1, :bar])  # true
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

## have_elements

Checks whether a collection contains a set of items that satisfies some criteria.
The `===` operator is used for this check.
This allows for things like regular expressions, types, and plain values to be used for comparison.
This matcher behaves the same as [have](#have), but takes an array as an argument.

### Syntax

```crystal
have_elements([ITEM_1, ITEM_2, ... ITEM_N])
```

### Examples

```crystal
expect([1, 2, 3]).to have_elements([1, 2])            # true
expect({:a, 'b', 3}).to have_elements([Symbol, Char]) # true
expect(%w(foo bar)).to have_elements([/bar/, /baz/])  # false
expect(%i[a b c]).to have_elements([:a, Int32])       # false
```

## contain_exactly

Checks that a collection contains exactly the specified items.
This ensures two collections have the same length, same items, and in the same order.
The `==` operator is used to test equality.

### Syntax

```crystal
contain_exactly(ITEM_1, ITEM_2, ..., ITEM_N)
```

The arguments are all of the items that are expected.
The items in the collection must be in the same order as the arguments.

Additionally, an order modifier can be added to the matcher. This is done by simply adding `.in_order` or `.in_any_order` to the end.

```crystal
contain_exactly(ITEM_1, ITEM_2, ..., ITEM_N).in_order
contain_exactly(ITEM_1, ITEM_2, ..., ITEM_N).in_any_order
```

The `.in_any_order` modifier is the default behavior when none is specified. The `.in_any_order` modifier does what you expect, and allows the collection to match elements in any order, but all elements must be present.

### Examples

```crystal
expect(%i[a b c]).to contain_exactly(:a, :b, :c) # true
expect([1, 2, 3]).to contain_exactly(1, 2)       # false

expect([3, 2, 1]).to contain_exactly(1, 2, 3).in_any_order # true
expect(%i[a b c]).to contain_exactly(:c, :b, :a).in_order  # false
```

## match_array

Checks that a collections contains exactly the specified items.
This ensures two collections have the same length, same items, and in the same order.
The `==` operator is used to test equality.

### Syntax

This matcher is identical to [contain_exactly](#contain_exactly),
except that it takes an array (or enumerable type) as an argument instead of multiple arguments.

```crystal
match_array(ARRAY)
```

Additionally, an order modifier can be added to the matcher. This is done by simply adding `.in_order` or `.in_any_order` to the end.

```crystal
match_array(ARRAY).in_order
match_array(ARRAY).in_any_order
```

The `.in_any_order` modifier is the default behavior when none is specified. The `.in_any_order` modifier does what you expect, and allows the collection to match elements in any order, but all elements must be present.

### Examples

```crystal
expect(%i[a b c]).to match_array(%i[a b c]) # true
expect([1, 2, 3]).to match_array([1, 2])    # false

expect([3, 2, 1]).to match_array([1, 2, 3]).in_any_order # true
expect(%i[a b c]).to match_array(%i[c b a]).in_order     # false
```

## start_with

Checks whether a collection starts with a value that satisfies some criteria.
Only the first item in the collection is inspected.
It is checked with the `===` operator.
This allows testing against types, regular expressions, plain values, and more.

### Syntax

```crystal
start_with(CRITERIA)
```

where `CRITERIA` is the value to match against.

### Examples

```crystal
expect([1, 2, 3]).to start_with(1)          # true
expect(%i[a b c]).to start_with(Symbol)     # true
expect(%w(foo bar)).to start_with(/foo/)    # true
expect([1, 2, 3]).to start_with(3)          # false
expect({:a, 2, "foo"}).to start_with(Int32) # false
```

## end_with

Checks whether a collection ends with a value that satisfies some criteria.
Only the last item in the collection is inspected.
It is checked with the `===` operator.
This allows testing against types, regular expressions, plain values, and more.

### Syntax

```crystal
end_with(CRITERIA)
```

where `CRITERIA` is the value to match against.

### Examples

```crystal
expect([1, 2, 3]).to end_with(3)          # true
expect(%i[a b c]).to end_with(Symbol)     # true
expect(%w(foo bar)).to end_with(/bar/)    # true
expect([1, 2, 3]).to end_with(1)          # false
expect({:a, 2, "foo"}).to end_with(Int32) # false
```

## be_empty

Checks if the collection has nothing in it.

### Syntax

```crystal
be_empty
```

### Examples

```crystal
expect([] of Int32).to be_empty # true
expect(%i[a b c]).to be_empty   # false
```

## have_key

Checks if a `Hash` or `NamedTuple` has a key.
The `#has_key?` method is used for this check.

### Syntax

```crystal
have_key(KEY)
has_key(KEY)
```

### Examples

```crystal
expect({foo: "bar"}).to have_key(:foo)         # true
expect({"lucky" => 7}).to have_key("lucky")    # true
expect({fizz: "buzz"}).to have_key("fizzbuzz") # false
expect({"unlucky" => 13}).to have_key("lucky") # false
```

## have_value

Checks if a `Hash` or `NamedTuple` has a value.
The `#has_value?` method is used for this check.

### Syntax

```crystal
have_value(VALUE)
has_value(VALUE)
```

### Examples

```crystal
expect({foo: "bar"}).to have_value("bar")        # true
expect({"lucky" => 7}).to have_value(7)          # true
expect({fizz: "buzz"}).to have_value("fizzbuzz") # false
expect({"unlucky" => 13}).to have_value(7)       # false
```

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

Checks that all elements in a collection satisfy another matcher.
The actual value must be an `Enumerable`.

### Syntax

Any compatible matcher can be used.

```crystal
all(MATCHER)
```

### Examples

```crystal
array = [1, 2, 3, 4, 5]
expect(array).to all(be_a(Int32)) # true
expect(array).to all(be_even)     # false
expect(array).to all(be_lt(10))   # true
```