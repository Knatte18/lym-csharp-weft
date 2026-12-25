# Round a number that ends a sentence in OutputScrubber

`OutputScrubber.Scrub` rewrites every free-standing number to 10 significant digits,
but it skipped a number followed by a full stop.
A line such as `drop is 0.123456789012345.` was therefore compared unrounded,
and noise in the last digits could show up as a deviation from the baseline.
The line now becomes `drop is 0.123456789.`.

The number pattern refused a match before any dot.
It now refuses one only before a letter, a digit, an underscore, or a dot that one of these or another dot follows.

Design decisions:

- A part of a dotted token such as `1.2.3` stays untouched, as before.
- A number before two or more dots, such as an ellipsis or a range `1..5`, also stays untouched:
  only a single dot counts as a full stop.
- None of the built-in regression cases prints a number before a full stop, so their baselines need no new capture.

The new case is a row in the existing table test of `OutputScrubberTests`.

## Merge danger

**Door:** two-way
**Blast radius:** regression
