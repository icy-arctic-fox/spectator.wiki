Spectator is functionally equivalent to and has all of the features of Crystal's built-in Spec.
Spectator may implement things differently and produce a slightly different output.
But for all intents and purposes, it is fully compatible.

Migrating from existing specs written for Crystal's default spec is easy.
There are just a few steps to follow and everything should work just as it did with the default Spec.
There might be a chance things don't work right away,
like if there's macros being used in an unexpected way.
If this is the case, feel free to [log an issue](https://gitlab.com/arctic-fox/spectator/issues/new) and we'll try to work it out.

## Add Spectator as a Dependency

This is fairly straightforward.
Add a development dependency on Spectator to your shard's YAML file (`shard.yml`).

```yaml
development_dependencies:
  spectator:
    gitlab: arctic-fox/spectator
```

After that, run `shards` to grab Spectator.

## Include Spectator

Spectator needs to be included in your spec code.
The easiest way to do this is to use a `require` in your `spec_helper.cr` file.
Typically specs have a `spec_helper.cr` file that defines common code to include for every spec.
If you don't have that file, go ahead and create it.
Include Spectator by requiring it.

```crystal
# In spec_helper.cr
require "spectator"
```

Unless you plan to immediately switch to the "expect" syntax,
all of the specs probably still use the "should" syntax.
To enable the "should" syntax, include `spectator/should`.

```crystal
# In spec_helper.cr
require "spectator"
require "spectator/should"
```

For more details, see the documentation on [should syntax](Should).
If you have `require "spec"` in your code, remove it.
It will cause conflicts if both frameworks are loaded at the same time.

## Prefix `describe` Blocks

The last thing that needs to be done is establishing the Spectator context.
Spectator does not put any methods or macros in the top-level namespace.
This means that we can't use `describe` or `context` at the top-level.
Specs using the default Spec framework usually look like this:

```crystal
describe SomeClass do
  # ...
end
```

Spectator requires a `Spectator.` prefix on `describe` for the top-level block.
Add the prefix to all of your spec files.
This may be a lot if you're big into testing :frowning: 

```crystal
Spectator.describe SomeClass do
  # ...
end
```

You **do not** need to (and shouldn't) add `Spectator.` to any nested `context` or `describe` blocks.
Only the top-level block needs it.

### Run

At this point, your specs should be migrated to use Spectator.
Go ahead and run `crystal spec`.
Everything should run as it did before, but the output may look a little different.