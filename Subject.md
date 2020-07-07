Subjects in specs are used to identify what is being tested.
By using subjects, test code becomes more readable and concise.
Specs can also be DRY'd up quite a bit by defining subjects and test values.

## `subject`

The `subject` method defines the "thing" being tested (SUT).
Once a subject is defined, it is available to all tests in the same context and nested contexts.
However, a subject can be overridden by nested contexts.

The following code defines a subject as a new `User`.

```crystal
subject { User.new }
```

Then in an example block, `subject` can be used to reference the user instance.

```crystal
it "has the expected name" do
  expect(subject.name).to be("Bob")
end
```

The subject is cached per example.
This means that the same instance/value in the `subject` block is used everywhere that `subject` is used.
It is also lazy-initialized, so the subject is not created until it is first referenced.

```crystal
subject { Time.utc }

it "uses the same instance" do
  now = subject
  sleep(5)
  expect(subject).to eq(now) # subject is not re-evaluated.
end
```

Underneath, subjects use `let` with a name of `subject`.

### Named Subjects

Subjects can be named.
However, only the last one defined can be referenced with `subject`.
Typically, `let` should be used instead in this situation,
but there are cases where multiple subjects might be under test.

```crystal
subject(array1) { [1, 2, 3] }
subject(array2) { [4, 5, 6] }

it "has different elements" do
  expect(array1).to_not eq(subject) # array2 would also work here.
end
```

### Shorthand for Subjects

One of the benefits of using subjects is the shorthand syntax it allows.
It can be repetitive to write `expect(subject)` everywhere.
Instead, `is_expected` can be used.

```crystal
# These two are identical!
expect(subject).to eq(42)
is_expected.to eq(42)
```

This also makes "it shorthand" syntax even more useful.

```crystal
subject { "foobar" }

it { is_expected.to start_with(/foo/) }
```

Code can be reduced even more when using subjects.
These are all functionally equivalent:

```crystal
expect(subject).to eq(42)
is_expected.to eq(42)
should eq(42)
is(42)
```

And the same with negated matching:

```crystal
expect(subject).to_not eq(42)
is_expected.to_not eq(42)
should_not eq(42)
is_not(42)
```

## `let` and `let!`

Arbitrary expressions can be named by using the `let` and `let!` methods.
The name can be used in examples to retrieve the value (basically a method).
This can be used to define a value once and reuse it in multiple examples.
The name can be a symbol or a literal - same as `Object#getter`.

For instance:

```crystal
let(string) { "foobar" }

it "isn't empty" do
  expect(string.empty?).to be_false
end

it "is six characters" do
  expect(string.size).to eq(6)
end
```

The value is lazy-evaluated - meaning that it is only created on the first reference to it.
When using `let`, the value is cached, so the same value is returned with consecutive calls.

```crystal
let(current_time) { Time.utc }

it "lazy evaluates" do
  now = current_time
  sleep 5
  expect(current_time).to eq(now)
end
```

However, the value is not reused across tests.
It will be reconstructed the first time it is referenced in the next test.

```crystal
let(array) { [0, 1, 2] }

it "modifies the array" do
  array[0] = 42
  expect(array).to eq([42, 1, 2])
end

it "doesn't carry across tests" do
  array[1] = 777
  expect(array).to eq([0, 777, 2])
end
```

On the other hand, `let!` initializes the value before the test.
The value is cached and reused..

```crystal
let!(current_time) { Time.utc }

it "evaluates immediately" do
  sleep 5
  expect(current_time).to_not eq(Time.utc)
end
```

The same name can be used in nested contexts.
Doing so will override the outer context's.

## `described_class` and Implicit Subjects

Typically specs describe a type.
When Spectator thinks a type is being described by a context,
it will define a couple of utility methods.
The first is `described_class`.
This will refer to the type that is being described.

For instance:

```crystal
Spectator.describe MyShard::Models::User do
  describe "#initialize" do
    it "creates a guest by default" do
      expect(described_class.new.guest?).to be_true
    end
  end
end
```

Additionally, an implicit `subject` method is created.
The implicit subject simply creates a new instance of the described class.

```crystal
Spectator.describe MyShard::Models::User do
  describe "#initialize" do
    it "creates a guest by default" do
      expect(subject.guest?).to be_true
    end
  end
end
```

If arguments need to be provided to the initializer,
pass them as arguments to `subject`.

```crystal
Spectator.describe MyShard::Models::User do
  describe "#initialize" do
    it "has the expected first name" do
      user = subject(first_name: "Bob")
      expect(user.first_name).to eq("Bob")
    end
  end
end
```

## `super`

The `super` keyword can be used to modify the subject from the outer context.
For instance:

```crystal
describe "outer" do
  subject { foo.to_s }

  describe "nested" do
    subject { super.upcase }

    it { should eq("FOOBAR") }
  end
end
```

## Putting it all Together

```crystal
Spectator.describe MyShard::Models::User do
  # Values and general-purpose subject for all tests that need it.
  let(first_name) { "Bob" }
  let(last_name) { "Ross" }
  subject(user) { described_class.new(first_name: first_name, last_name: last_name) }

  describe "#name" do
    # Narrow scope of subject to just the method being tested.
    subject { user.name }

    it "is the first and last name" do
      is_expected.to start_with(first_name)
      is_expected.to end_with(last_name)
    end
  end

  describe "#first_name" do
    # Redefining the first name and subject for this context.
    let(first_name) { "Joe" }
    subject { user.first_name }

    it "is the expected value" do
      is_expected.to eq(first_name)
    end
  end

  describe "#last_name" do
    let(last_name) { "Smith" }
    subject { user.last_name }

    it "is the expected value" do
      is_expected.to eq(last_name)
    end
  end
end
```