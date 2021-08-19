There are some situations that take one or more inputs and produce multiple outputs based on those inputs.
These situations can be very tedious to write and hard to follow when reading a spec.
This is the case that the `provided` syntax handles.
It is a very concise syntax that drastically shortens the amount of code needed.

Take the following example:

```crystal
Spectator.describe User do
  subject(user) { User.new(age) }

  context "when 10" do
    let(age) { 10 }

    describe "#can_drive?" do
      subject { user.can_drive? }

      it "is false" do
        is_expected.to be_false
      end
    end

    describe "#can_vote?" do
      subject { user.can_vote? }

      it "is false" do
        is_expected.to be_false
      end
    end
  end

  context "when 16" do
    let(age) { 16 }

    describe "#can_drive?" do
      subject { user.can_drive? }

      it "is true" do
        is_expected.to be_true
      end
    end

    describe "#can_vote?" do
      subject { user.can_vote? }

      it "is false" do
        is_expected.to be_false
      end
    end
  end

  context "when 18" do
    let(age) { 18 }

    describe "#can_drive?" do
      subject { user.can_drive? }

      it "is true" do
        is_expected.to be_true
      end
    end

    describe "#can_vote?" do
      subject { user.can_vote? }

      it "is true" do
        is_expected.to be_true
      end
    end
  end
end
```

Even with [subjects](Subject), it is very verbose for testing such a small feature.
There's also a lot of repetition.
Let's DRY it up with `provided`.

```crystal
subject(user) { User.new(age) }

provided age: 10 do
  expect(user.can_drive?).to be_false
  expect(user.can_vote?).to be_false
end

provided age: 16 do
  expect(user.can_drive?).to be_true
  expect(user.can_vote?).to be_false
end

provided age: 18 do
  expect(user.can_drive?).to be_true
  expect(user.can_vote?).to be_true
end
```

Short and sweet.

One or more assignments can follow the `provided` keyword.

```crystal
subject(distance) { Point.distance_between(x1, y1, x2, y2) }

provided x1: 0, y1: 0, x2: 3, y2: 4 do
  expect(distance).to eq(5)
end
```

Each `provided` block is its own example.