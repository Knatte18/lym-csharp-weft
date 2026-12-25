# Round a number that ends a sentence in scrubbed output

`OutputScrubber.Scrub` rounds free-standing numbers to 10 significant digits,
but it skipped a number followed by a full stop, so `drop is 0.123456789012345.` was compared unrounded.
It now scrubs to `drop is 0.123456789.`, and a test case in `OutputScrubberTests` covers this.

The number pattern treats a single dot that no letter, digit, underscore or dot follows as a full stop.
A number followed by a dot and one of those, as in `1.2.3` or an ellipsis, stays untouched.

`BaselineHarness.Compare` scrubs only the current output, not the stored baseline.
A baseline captured before this change that holds such a number unrounded now reports drift on that line
until it is captured again.

## Merge danger

**Door:** two-way
**Blast radius:** regression
