A spec is composed of two main pieces: contexts and examples.
Contexts are also referred to as example groups.

All examples on this page will show the entire spec file
to reduce confusion as to where the various parts can be used.

Here's a basic spec:

```crystal
require "./spec_helper"

# Top-level context/example group.
Spectator.define MyCoolClass do
  # Nested context/example group.
  describe "#do_something" do
    # Subject desclaration.
    subject { described_class.do_something }

    # Example.
    it "does something" do
      # Assertion.
      is_expected.to_not be_nil
    end
  end
end
```

## Contexts (Example Groups)

### Nesting

### Test Values

### Hooks

### Special Groups

## Examples

### Pending Tests

### Short-hand Syntax