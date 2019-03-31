These matchers operate on strings.

[contain](#contain) | [have](#have) | [start_with](#start_with) | [end_with](#end_with) | [be_empty](#be_empty)

## contain

### Syntax

```crystal
contain(SUBSTRING)
contain(CHARACTER)
```

Multiple items can be searched for by simply adding more arguments.

```crystal
contain(ITEM_1, ITEM_2, ITEM_3, ..., ITEM_N)
```

### Examples

Strings can be checked for sub-strings and characters.

```crystal
expect("foobar").to contain("foo") # true
expect("foobar").to contain("baz") # false
expect("foobar").to contain('f')   # true
expect("foobar").to contain('z')   # false
```

And searching for multiple items to exist:

```crystal
expect("fizzbuzz").to contain("fizz", "buzz") # true
expect("foobar").to contain('a', 'b', 'c')    # false
```

## have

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
