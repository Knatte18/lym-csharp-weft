```yaml
lens: numerics
outcome: reported
```

Task: review the diff through the numerics lens, read-only.

**List: numeric cases traced through `NumberPattern` and `Scrub`** (by reading, not by running)

| Input | Result | Correct |
|---|---|---|
| `0.123456789012345.` | `0.123456789.` (the 10th digit is a trailing zero, which `G10` drops) | yes |
| `-0.50.` | `-0.5.` | yes |
| `1e-5.` | `1E-05.`, the same form as without the full stop | yes |
| `10.` | `10.` | yes |
| `12345678901.` | `1.23456789E+10.`, the same `G10` loss an integer without a full stop already had | yes, consistent |
| `1e999.` | `∞.`, the same overflow result as `1e999` without a full stop | not caused by the diff |
| `1.2.3`, `1.2.3.`, `10.0.0.1.` | untouched: the lookahead rejects each shorter backtracked match, and the lookbehind rejects later parts | yes |
| `1.25.3`, `1.5e3.2` | untouched: a shorter match is followed by a digit, `e` or `.digit` | yes |
| `1..5`, `5...` | untouched | yes |

- **Parsing:** the full stop is in the lookahead, not in `match.Value`, so `double.Parse` never receives a trailing dot. Parsing and formatting both use the invariant culture.
- **Floating-point equality:** the diff adds no `==` on doubles. `BaselineHarness` compares scrubbed strings.
- **Casts, units and physical ranges:** the diff touches none.

**Findings:** none.

**Evidence:** `dotnet/src/LymCsharp.Regression/OutputScrubber.cs:49-61`, `dotnet/src/LymCsharp.Regression/BaselineHarness.cs:57-71`, `dotnet/tests/LymCsharp.Regression.Tests/OutputScrubberTests.cs:16-22`.

**Tool calls:** none. No throwaway repository created.
