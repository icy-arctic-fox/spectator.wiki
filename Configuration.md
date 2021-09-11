Spectator supports multiple ways for configuration.
The most common, and easiest is to just provide [command-line options](Command-Line-Usage).
Additionally, configuration can be set project-wide in two different ways.
The first is to configure Spectator from the `spec_helper.cr` file.

```
# In spec_helper.cr

Spectator.configure do |config|
  config.fail_blank
  config.randomize
  config.profile
end
```

The other is to create a `.spectator` file in the current directory (typically the root of the repository).
The file contains [command-line options](Command-Line-Usage) to automatically inject when `crystal spec` is run.
Each argument should be on its own line.

```text
--fail-blank
--rand
--profile
```

Configuration is loaded in the following order, where items at the bottom override items at the top.

1. `Spectator.configure` block
2. `.spectator` file
3. Command-line options

For the configuration block, the following methods are available:

```crystal
Spectator.configure do |config|
  config.fail_fast                  # Enables fail-fast mode.
  config.fail_fast = true           # Enables or disables fail-fast mode.

  config.fail_blank                 # Enables fail-blank mode.
  config.fail_blank = true          # Enables or disables fail-blank mode.

  config.dry_run                    # Enables dry-run mode.
  config.dry_run = true             # Enables or disables dry-run mode.

  config.seed = 12345               # Sets the seed used for the random number generator.
  config.randomize                  # Randomizes test execution order.
  config.randomize = true           # Enables or disables running tests in a random order.

  config.profile                    # Displays profiling information.
  config.profile = true             # Enables or disables displaying profiling information.

  config.before_suite do            # Runs a block of code before the test suite.
  end

  config.after_suite do             # Runs a block of code after the test suite.
  end

  config.before_all do              # Runs a block of code before all top-level group.
  end

  config.after_all do               # Runs a block of code after each top-level group.
  end

  config.before_each do |example|   # Runs a block of code before each example.
  end

  config.after_each do |example|    # Runs a block of code after each example.
  end

  config.around_each do |example|   # Runs a block of code around each example.
    example.call
  end

  config.add_node_filter(filter)    # Adds a test filter.

  config.formatter = formatter      # Sets the primary output formatter.
  config.add_formatter(formatter)   # Adds a secondary output formatter.

  # Specifies one or more tags to constrain running examples to.
  config.filter_run_including :tag, tag2: "value"

  # Specifies one or more tags to exclude from running examples.
  config.filter_run_excluding :tag, tag2: "value"

  # Specifies one or more tags to filter on only if they're present in the spec.
  config.filter_run_when_matching :focus
end
```

For more details, see the [generated documentation](https://arctic-fox.gitlab.io/spectator/Spectator/Config/Builder.html).