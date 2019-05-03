Output matchers currently aren't implemented.
Sorry about that!

Output matchers would look something like this:

```crystal
expect { write_stuff }.to output("foo")
expect { display_error }.to output(/error/).to_stderr
```