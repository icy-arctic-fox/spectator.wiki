Tags can be added to any example or group in a spec.
Typically, tags are used to filter examples.

Tags are symbols with an optional value.
They are specified after the example or group name.
Multiple tags can be specified in this way.

```crystal
it "does a thing", :my_tag do
  # ...
end

it "does another thing", useful: "perhaps" do
  # ...
end
```

Examples will inherit any tags from their parent groups.
Tags with the same name can be overridden (with a different value).
If a tag's value is false or nil, the tag is removed.

```crystal
describe "awesome feature", :tag1 do
  it "does a thing", :tag2 do |example|
    expect(example.tags).to eq([:tag1, :tag2])
  end

  it "does another thing", :tag3, tag1: false do |example|
    expect(example.tags).to eq([:tag3])
  end
end
```

Some tags have special meaning.
The `pending` and `skip` tags mark an example (or all examples in a group) as skipped.
A reason for the skip can be provided with the tag value.

```crystal
it "doesn't do a thing", :skip do
  # ...
end

it "will eventually do something", pending: "Not implemented yet!" do
  # ...
end
```

The `focus` tag indicates that only examples with this tag will run by default with `crystal spec`.
All other examples are omitted from the run.
This can be used for quick feedback on problematic areas actively being debugged.
An `f` can be prefixed to any example or group as a short-cut to adding the focus tag.

```crystal
it "does a thing", :focus do
  # ...
end

fit "does something else" do
  # ...
end
```

Tags and their values can be accessed at runtime.
Values are converted to and always stored as strings.

```crystal
it "does a thing", answer: "foobar" do |example|
  expect(example.metadata[:answer]).to eq("foobar")
end
```