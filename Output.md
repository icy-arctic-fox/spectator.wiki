Spectator supports multiple output formats.
The output format matches the default Crystal Spec output closely.

## Dots

The dots formatter is the default output format.
It will display a dot for every successful test,
an `F` for every failure, an `E` for every error,
and a `*` for every skipped test.
At the end, there will be a summary.
The summary includes how long it took to run the tests and totals.
If there were any failures, those will be displayed as well.
Output will be colorized based on the result.
Green for success, yellow for pending, red for failure, and purple for error.

### Failure Output

The output for a failure includes lots of information.
The exact values it displays depends on the expectation and matcher used.

```text
  1) Point#translate moves x negative     <-- Failure number and example name
     Failure: x is less than 10 (using <)     <-- Reason the expectation failed

       expected: >= 10     <-- Expected and actual values
         actual: 5             The values here depend on the matcher.

     # spec/point_spec.cr:25     <-- The source location of the example.
```

The failure reason/message will have [expression labels](Expression-Labels) from the source code, if available.
The expected and actual values will be the real values used in the test.
Also, don't let the failure message confuse you.
It is phrased as what went wrong, not what should have happened.
Errors will display a stack trace.

## Document

The document formatter is exactly the same as the dots formatter,
except that it shows the example group and name as they are run.
A tree-like structure will be displayed as tests run.
Use the `-v` command-line option to enable document output.

## JSON

The JSON output format is the most detailed of all the formats.
It obviously produces a JSON output.
The output is not formatted (beautified),
so you'll want to look at it in an editor or use a tool like [jq](https://stedolan.github.io/jq/).
Here's an example output for reference:

```json
{
  "examples": [
    {
      "name": "String#size is the length of the string",
      "location": "test_helper_methods.cr:19",
      "result": "success",
      "time": 9.638e-06,
      "expectations": [
        {
          "satisfied": true,
          "expected": "subject is length (using ==)",
          "actual": "subject is length (using ==)",
          "values": {
            "expected": "10",
            "actual": "10"
          }
        }
      ]
    }
  ],
  "totals": {
    "examples": 1,
    "success": 1,
    "fail": 0,
    "error": 0,
    "pending": 0,
    "remaining": 0
  },
  "timing": {
    "runtime": 7.53e-05,
    "examples": 9.638e-06,
    "overhead": 6.5662e-05
  },
  "result": "success"
}
```

Enable JSON output by using the `--json` command-line option.

## TAP

[TAP](https://testanything.org/) is a very simple protocol for reporting test results.
It looks something like this:

```text
1..6
ok 1 - User age = 10 #can_drive? is false
ok 2 - User age = 10 #can_vote? is false
ok 3 - User age = 16 #can_drive? is true
ok 4 - User age = 16 #can_vote? is false
ok 5 - User age = 18 #can_drive? is true
ok 6 - User age = 18 #can_vote? is true
```

Enable TAP output by using the `--tap` command-line option.

## JUnit

The JUnit formatter produces an XML report.
The report will have the specs "java-ified".
For instance packages will be generated from spec file paths.

Enable JUnit output by using the `--junit_output DIR` command-line option.
The directory to place the report in must be specified.
A file named `output.xml` will be created in that directory.
This output formatter doesn't change what is sent to STDOUT.
So it can be used in conjunction with any of the other output formats.