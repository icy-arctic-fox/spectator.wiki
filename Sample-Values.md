Sometimes you want to run a set of tests multiple times, but with different values.
This is where the `sample` context type comes in.
The `sample` and `random_sample` contexts (aka example groups) repeat all tests within them for a set of values.
This is a great way to test values that might cause problems.

```crystal
sample [-1, 0, 1, 42] do |integer|
  it "accepts the value" do
    values.add(integer)
    expect(values).to end_with(integer)
  end
end
```

Following the `sample` keyword should be a collection.
The collection can be a literal, [helper method](Helper-Methods), or value from [let](Subject#let-and-let).

```crystal
def integers
  [-1, 0, 1, 21]
end

sample integers do |integer|
  it "accepts the value" do
    values.add(integer)
    expect(values).to end_with(integer)
  end
end
```

A count can be specified after the collection, if the number of iterates should be limited.

```crystal
def lots_of_integers
  -100..100
end

sample lots_of_integers, count: 5 do |integer|
  it "accepts the value" do
    values.add(integer)
    expect(values).to end_with(integer)
  end
end
```

The block argument given to `sample` is optional.
If omitted, then `value` can be used instead of the block argument's name.

```crystal
def lots_of_integers
  -100..100
end

sample lots_of_integers, count: 5 do
  it "accepts the value" do
    values.add(value)
    expect(values).to end_with(value)
  end
end
```

`random_sample` has the same syntax as `sample`, but the count is required.
And, of course, it randomly selects values from the collection.

```crystal
def lots_of_integers
  -100..100
end

random_sample lots_of_integers, count: 5 do |integer|
  it "accepts the value" do
    values.add(integer)
    expect(values).to end_with(integer)
  end
end
```

The `sample` and `random_sample` blocks can have other example groups
and even `sample` and `random_sample` blocks nested in them.

```crystal
sample [1, 2, 3] do |integer|
  sample %i[a b c] do |symbol|
    let(coord) { "#{symbol}#{integer}" }

    context "when hit" do
      before_each { place_ship(coord) }

      it "sinks the ship" do
        Battleship.fire(coord)
        expect(Battleship.at(coord).status).to be(:sunk)
      end
    end

    context "when miss" do
      before_each { place_ship("0a") }

      it "misses the ship" do
        Battleship.fire(coord)
        expect(Battleship.at(coord).status).to be(:miss)
        expect(Battleship.at("0a").status).to be(:ship)
      end
    end
  end
end
```