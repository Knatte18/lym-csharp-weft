```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens on `NumberPattern` in `OutputScrubber.cs`. I traced every case by hand and ran nothing.

**The diff changes one thing: the lookahead `(?!\w|\.[\w.])`. `Scrub`'s replace callback is reached with new inputs.**

| Branch | Case | Result |
|---|---|---|
| Dot then end of line | `drop is 0.123456789012345.` | The full token matches and gives `0.123456789.`. Correct. The old pattern failed at every backtrack, so the new row fails without the fix. |
| Dot then space, quote or bracket | `1.50. Next`, `1.50."`, `(1.50.)` | Matches `1.50`, gives `1.5`. Correct. |
| Integer, negative, exponent | `10.`, `-0.50.`, `1e-5.` | Gives `10.`, `-0.5.`, `1E-05.`. Correct. |
| Dot then digit, with backtracking | `1.2.3`, `1.2.3.` | `1.2` is refused by `.3`, and `1` by `.2`. The lookbehind refuses `2` and `3`. Untouched, correct. |
| Backtracking over digits | `12.5abc` | `12.5` is refused by `a`, `12` by `.5`, `1` by `2`. Untouched, correct. |
| Backtracking over the exponent | `1e5.2`, `1.2e5x` | The shorter match is refused by `e`. Untouched, correct. |
| Dot then dot | `1.5...`, `1..5` | Untouched. Correct: neither is a single full stop. |
| Dot then letter or underscore | `1.txt`, `1._x` | Untouched, correct. |
| No dot follows | `m3/s`, `x = 1.27` | Same as before, correct. |
| Empty line | `""` | No match, returns `""`. Correct. |
| Dot then other punctuation | `1.10.*` | Becomes `1.1.*`; it was untouched before. See finding 1. |
| Callback failure | `1e999.` | `double.Parse` returns infinity and does not throw, so it prints `Infinity.`. `1e999` without the dot already did this, so it is not a finding. |

**Findings**

1. **NIT, `design`, `dotnet/src/LymCsharp.Regression/OutputScrubber.cs:60`:** a dot followed by any punctuation counts as a full stop, so a dotted wildcard such as `1.10.*` is now rewritten to `1.1.*`.
   - **Evidence:** `OutputScrubber.cs:60` refuses a dot only before `[\w.]`. The board entry says a number glued to a dot stays untouched.
   - **Impact:** very small. No built-in case prints such a token (`RegressionCases.cs:55-69`), and `1.10` with no trailing dot was already rewritten.
   - **Possible fix:** also refuse a dot before `*`. An allow-list of what may follow a full stop would risk missing real sentence ends.

I found no other correctness defects.

Tool calls: none. Throwaway repositories: none.
