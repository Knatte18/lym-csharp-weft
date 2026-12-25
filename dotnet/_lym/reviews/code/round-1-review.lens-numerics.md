```yaml
lens: numerics
outcome: reported
```

Task: numerics lens over the `PipeFlowResult` → `PipeFlowSolution` rename diff.

**Checked, per hunk**
- `PipeFlow.cs:6-11`, record declaration: only the type name changes. Member names, their order, types (`double`) and unit suffixes are the same. Correct.
- `PipeFlow.cs:43`, `Calculate` return type: no arithmetic touched. Correct.
- `PipeFlow.cs:51`, constructor call: the argument order `velocity, reynolds, Classify(reynolds), f, drop` still matches the record's parameters, with velocity in m/s and drop in Pa. No swap among the `double` arguments. Correct.
- `ResultFormatter.cs:18`, `Format` parameter type: the body still reads `PressureDropPascals` as `UnitCatalog.Pascal` and converts once. Correct.
- `ResultFormatterTests.cs:23`, whitespace in the `TestCase`: the values are still `0.0, 0.0, Laminar, 0.0, "Pa"`, so the zero case still reaches the `value == 0` branch. Correct.
- `ResultFormatterTests.cs:31`, constructor call: same argument order, with 0.02 still the friction factor. Correct.

The diff adds or changes no floating-point comparison, cast, rounding, unit conversion or range check. The exact `value == 0` comparison at `ResultFormatter.cs:32` predates the diff and is sound, since it guards `Log10(0)`.

**Findings:** none.

**Tool calls:** none. No throwaway repositories created.
