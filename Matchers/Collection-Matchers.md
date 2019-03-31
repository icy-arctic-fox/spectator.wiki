[contain](#contain) | [have](#have) | [contain_exactly](#contain_exactly) | [match_array](#match_array) | [start_with](#start_with) | [end_with](#end_with) | [be_empty](#be_empty) | [have_key](#have_key) | [have_value](#have_value) | [be_within](#be_within) | [all](#all) | [all_satisfy](#all_satisfy)

## contain

### Syntax

### Examples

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
