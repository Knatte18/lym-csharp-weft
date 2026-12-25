---
verdict: APPROVED
---

The diff makes the change the board entry asks for, in the two files it names, and no finding is kept.

## Focus questions

- **Glued tokens stay untouched: not a defect.**
  Backtracking opens no new match.
  A shorter match always ends before a digit, an `e`, or a dot that a digit follows, and the lookahead refuses each.
  Running the new pattern through `grep -P` gave no match in `1.2.3.`, `1..5`, `1.5...`, `1.23456789012e5x`, `1.50._`, `1.2.x` and `12.50abc`.
- **Numbers that end a sentence are rounded: not a defect.**
  The same run matched the whole number in `0.123456789012345.`, `-5.0e-3.`, `1.50."` and `(2.50.)`.
  Integers and a full stop before a space take the same path, checked by reading.
  The full stop stays outside the match, so `double.Parse` never receives it.
- **The added case fails without the fix, by reading.**
  The old lookahead `(?![\w.])` refuses the whole number before the last dot and every shorter match, so the line would come back unchanged.
  I did not run the old pattern.
  The `version 1.2.3` and `m3/s` rows are unchanged and still check glued numbers.
  All 31 tests of `LymCsharp.Regression.Tests` pass on this tree.
- **Comments and commit message: not a defect.**
  The new comment gives the reason for the lookahead, and the `Root-Cause:` trailer names the defect the diff removes.

## Rejected

- `lens:code-correctness`, NIT, `OutputScrubber.cs:60`: a dotted wildcard such as `1.10.*` now becomes `1.1.*`.
  The behaviour is real, but no built-in case prints such a token.
  Refusing a dot before `*` would leave a sentence end inside emphasis, such as `*drop is 0.50.*`, unrounded, which is the bug this task fixes.
