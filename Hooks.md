Hooks can be used to execute code before and after tests.
There are two categories of hooks.
The first sets up the environment for testing and cleans it up.
The second handles pre- and post-conditions.

[before_each](#before_each-and-after_each) | [before_all](#before_all-and-after_all) | [after_each](#before_each-and-after_each) | [after_all](#before_all-and-after_all) | [around_each](#around_each) | [pre_condition](#pre-and-post-conditions) | [post_condition](#pre-and-post-conditions)

## `before_each` and `after_each`

The `before_each` hook identifies code that should be run before a test.
The code is run before every test in the same context as the hook and all nested contexts.
The `after_each` hook does the same, but for code that runs after a test.
Inside a [sample](Sample-Values) block, the hooks are run for every example of every iteration.
These hooks are typically used for setting up an environment or scenario for the test and cleaning up after.
If a hook raises an error, the current example will be skipped and marked as an error.

```crystal
before_each { DB.populate_with_sample_data } # 1
after_each { DB.empty }

it "does something" do
  # 2
end
```

The hooks can use values and methods in the context like examples can.
Hooks are invoked in the same scope as the example code.

```crystal
let(array) { [1, 2, 3] }
before_each { array << 4 }
```

If multiple hooks of the same type are specified, then they are run in the order they were defined.

```crystal
before_each { Thing.first }  # 1
before_each { Thing.second } # 2
```

With nested contexts, the outer blocks will run first for before hooks.
Conversely, outer blocks run last for after hooks.

```crystal
describe Something do
  before_each { Something.start } # 1
  after_each { Something.finish } # 5

  describe "#foo" do
    before_each { Something.foo } # 2
    after_each { Something.bar } # 4

    it "does a cool thing" do
      # 3
    end
  end
end
```

## `before_all` and `after_all`

The `before_all` hook identifies code that should be run before all tests in a context.
The code is run before any tests in the same context as the hook and all nested contexts.
The `after_all` hook does the same, but for code that runs after a test.
These hooks run only once.
However, inside a [sample](Sample-Values) block, the hooks are run once for every iteration.
If a hook raises an error, the current example will be skipped and marked as an error.

When possible, the `before_each` and `after_each` hooks should be used instead.
Those can establish a known state for each test.
The tests that run between the hooks could alter the state and destabilize the other tests.
Since the `before_all` and `after_all` hooks run once per context,
that state can't be guaranteed to be the same for all tests.
Although, there are some cases where it is more reasonable to use `before_all` and `after_all`.
One such case is when set-up and tear-down is too expensive (or time consuming) to run for every test.

Execution order is the same as `before_each` and `after_each`.

```crystal
before_all { DB.populate_with_sample_data } # 1
after_all { DB.empty }

it "does something" do
  # 2
end
```

The hooks *cannot* use values and methods in the context like examples can.
These hooks aren't tied to any example, and can't reference variables in them.

```crystal
let(array) { [1, 2, 3] }
before_all { array << 4 } # DOES NOT WORK!
```

If multiple hooks of the same type are specified, then they are run in the order they were defined.

```crystal
before_all { Thing.first }  # 1
before_all { Thing.second } # 2
```

With nested contexts, the outer blocks will run first for before hooks.
Conversely, outer blocks run last for after hooks.

```crystal
describe Something do
  before_all { Something.start } # 1
  after_all { Something.finish } # 5

  describe "#foo" do
    before_all { Something.foo } # 2
    after_all { Something.bar } # 4

    it "does a cool thing" do
      # 3
    end
  end
end
```

When the "each" and "all" hooks are mixed together,
`before_all` runs first and `after_all` runs last.

```crystal
describe Something do
  before_all { DB.setup } # 1
  after_all { DB.cleanup } # 7

  before_each { DB.start_transaction } # 3
  after_each { DB.abort_transaction } # 6

  describe "#foo" do
    before_each { DB.add_sample_data } # 2
    after_each { DB.remove_sample_data } # 5

    it "does a cool thing" do
      # 4
    end
  end
end
```

## `around_each`

The `around_each` hook wraps an example.
This can be used as an alternative to `#before_each` and `#after_each` hooks.
It is typically used in cases where a test must be run inside a block.
The same rules for "each" hooks apply to this hook.

```crystal
around_each do |proc|
  Thing.run do
    proc.call
  end
end

it "does something" do
  # ...
end
```

The hook is provided a `proc` as an argument.
That proc must be called in order to run the example.

```crystal
around_each do |proc|
  Thing.run do
    # Missing proc.call
  end
end

it "does something" do
  # Whoops! This is never run.
end
```

The hook can use values and methods in the context like examples can.
It is called in the same scope as the example code.

```crystal
let(array) { [1, 2, 3] }
around_each do |proc|
  array << 4
  proc.call
  array.pop
end
```

If multiple `#around_each` blocks are specified, then they are run in the order they were defined.

```crystal
around_each { |p| p.call } # 1
around_each { |p| p.call } # 2
```

With nested contexts, the outer blocks will run first.
But the return from calling the proc will be in the reverse order.

```crystal
describe Something do
  around_each do |proc|
    Thing.foo # 1
    proc.call
    Thing.bar # 5
  end

  describe "#foo" do
    around_each do |proc|
      Thing.foo # 2
      proc.call
      Thing.bar # 4
    end

    it "does a cool thing" do
      # 3
    end
  end
end
```

When mixed with the other "each" and "all" hooks,
`around_each` starts execution after `before_each` and finishes execution before `after_each`.

**NOTE:** In v0.10.0 this behavior will be changed to match the [behavior of RSpec](https://relishapp.com/rspec/rspec-core/v/3-9/docs/hooks/around-hooks#per-example-hooks-are-wrapped-by-the-%60around%60-hook).
`around_each` hooks will start before `before_each` and finish after `after_each`.

```crystal
describe Something do
  before_all { DB.setup } # 1
  after_all { DB.cleanup } # 7

  around_each do |proc|
    Simulation.run do # 3
      proc.call
    end # 5
  end

  describe "#foo" do
    before_each { DB.start_transaction } # 2
    after_each { DB.end_transaction } # 6

    it "does a cool thing" do
      # 4
    end
  end
end
```

## Pre- and Post-conditions

Pre- and post-condition hooks are slightly different than before and after hooks.
These are typically used to check assumptions about the code being tested.
Identical expectations made in different examples can be DRY'd up with conditions.

The conditions are executed once per example in the context (and sub-contexts).
Inside a [sample](Sample-Values) block, the hooks are run for every example of every iteration.
If the condition fails, then the example fails.

Conditions can be used to check state before a test and that a test didn't do anything unexpected.
Additionally, they can use values and methods in the context like examples can.

```crystal
let(original_array) { array.dup }
pre_condition { expect(array).to_not be_nil }
post_condition { expect(array).to match_array(original_array) }

it "does something with the array" do
  # Test an operation on the array,
  # but the post_condition ensures the array wasn't modified.
end
```

If multiple condition blocks of the same type are specified, then they are run in the order they were defined.

```crystal
pre_condition { expect(array).to_not be_nil } # 1
pre_condition { expect(array.size).to eq(3) } # 2
```

With nested contexts, the outer pre-conditions conditions will run first.
Conversely, outer conditions will run last for post-conditions.

```crystal
describe Something do
  let(original_array) { array.dup }
  pre_condition { is_expected.to_not be_nil } # 1
  post_condition { expect(array).to match_array(original_array) } # 5

  describe "#foo" do
    pre_condition { expect(subject.foo).to_not be_nil } # 2
    post_condition { expect(array.size).to eq(3) } # 4

    it "does a cool thing" do
      # 3
    end
  end
end
```

Pre- and post-conditions run as-if they are part of the example code.

## Hook Ordering

Hooks and conditions run in the following order:

```crystal
Spectator.describe String do
  before_all { puts "outer before_all"  } # 1
  before_each { puts "outer before_each" } # 3

  after_all { puts "outer after_all" } # 17
  after_each { puts "outer after_each" } # 15

  around_each do |proc|
    puts "outer around_each begin" # 5
    proc.call
    puts "outer around_each end" # 13
  end

  pre_condition { puts "outer pre_condition" } # 7
  post_condition { puts "outer post_condition" } # 11

  describe "#foo" do
    before_all { puts "inner before_all" } # 2
    before_each { puts "inner before_each" } # 4

    after_all { puts "inner after_all" } # 16
    after_each { puts "inner after_each" } # 14

    around_each do |proc|
      puts "inner around_each begin" # 6
      proc.call
      puts "inner around_each end" # 12
    end

    pre_condition { puts "inner pre_condition" } # 8
    post_condition { puts "inner post_condition" } # 10

    it "does something" do
      puts "example code" # 9
    end
  end
end
```

Output:

```text
outer before_all
inner before_all
outer before_each
inner before_each
outer around_each begin
inner around_each begin
outer pre_condition
inner pre_condition
example code
inner post_condition
outer post_condition
inner around_each end
outer around_each end
inner after_each
outer after_each
inner after_all
outer after_all
```