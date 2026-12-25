```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff forces outside its own lines (lens code-affected-set).

**List: the one change, `NumberPattern` now matches a number before a single full stop**

| Member of the set | Status |
|---|---|
| `OutputScrubber.Scrub` (`OutputScrubber.cs:41-53`), the only user of the pattern | Covered. A match excludes the full stop, so `double.Parse` still gets only a number. |
| `BaselineHarness.RenderScrubbed`, used by both `Capture` and `Compare` (`BaselineHarness.cs:32,47,76-88`) | Covered. Both sides use the same scrubber. |
| `RegressionCommand.Run` and its `drift:` line | Covered. The line's shape is unchanged. |
| Lines from `RegressionCases.All` (`RegressionCases.cs:55-69`), `ResultFormatter.Format` and `Quantity.ToString` (`Quantity.cs:53`) | Covered. Their templates put no full stop straight after a number, so built-in case output does not change. |
| Stored baselines | Covered. None are tracked. A local `.baseline/` of the built-in cases needs no new capture. |
| `OutputScrubberTests` | Covered. The new row asserts the new behaviour, and `version 1.2.3` still asserts the old limit. |
| `BaselineHarnessTests`, `RegressionCommandTests` | Covered. No line in them has a number before a full stop. |
| Class summary (`OutputScrubber.cs:7-10`) and `README.md:24` | Covered. Both already state the rounding without an exception for a full stop, so the fix brings the code in line with them. |
| Comment above the pattern (`OutputScrubber.cs:58-59`) | Covered. The diff updates it with the new rule. |
| Rule documents | Covered. No `PATTERN.md` or `pattern/` is tracked and no declared changes were given. The rules in `CLAUDE.local.md` and `AGENTS.override.md` cover working method and describe no scrubber behaviour. |
| Stencils | None in the diff. |
| Commit message `cfc7dfb` | Covered. Its `Root-Cause:` trailer names the old lookahead, which the diff replaces. It has no departure or loosened-check trailer, and I found nothing that needs one. |

**Findings:** none.

**Tool calls**
1. Read `ResultFormatter.cs`, and searched for `ToString` definitions, `Fluid` constructions and strings with a digit or placeholder before a full stop. My context had the cases but not the code that formats their lines.
2. Listed the tracked files, read `RegressionCommandTests.cs`, and searched the repository for mentions of scrubbing. My context had neither that test file's contents nor a full list of baselines, docs and rule documents.

I created no throwaway repositories.
