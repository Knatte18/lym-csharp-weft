```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. New method `Quantity.ValueIn(IUnit)` (`src/LymCsharp.Units/Quantity.cs:53-56`)
   - Existing `ConvertTo` callers: signature and behaviour are unchanged, so nothing is forced. Covered.
   - Remaining `ConvertTo(...).Value` read in production code: `src/LymCsharp.Hydraulics/PipeFlow.cs:56`. It is still correct, and the goal names only `Pipe.From`. Not forced.
   - `src/LymCsharp.Reporting/ResultFormatter.cs:20` keeps the converted `Quantity` in a variable. Still correct, not forced.
   - `Quantity` is a record struct. A method adds nothing to its equality or to its explicit `ToString`, so `Parse` and the round-trip tests are unaffected. Covered.
   - Tests: `tests/LymCsharp.Units.Tests/QuantityTests.cs:17-18` asserts the value and `:61-62` asserts the dimension check. Covered.
   - Docs: `README.md` describes `LymCsharp.Units` only as unit conversion and lists no members. Nothing is stale.

2. `Pipe.From` body now uses `ValueIn` (`src/LymCsharp.Hydraulics/Pipe.cs:13-16`)
   - Callers: `src/LymCsharp.Regression/RegressionCases.cs:13`, `:18` and `:23`, and `tests/LymCsharp.Hydraulics.Tests/PipeFlowTests.cs:21`. The signature is the same and the arithmetic is the same through `ConvertTo`, so regression output does not move. Covered.
   - Exception for a wrong dimension: still `InvalidOperationException` with the same message, from `Quantity.cs:46`. Covered.

3. New summary on `Pipe.From` (`src/LymCsharp.Hydraulics/Pipe.cs:9`)
   - It matches the signature and the callers, which pass millimetres and metres. No other text describes the method. Covered.

4. Repository rules
   - There is no `PATTERN.md` or `pattern/`, and no declared PATTERN changes. Not applicable.
   - `CLAUDE.local.md` and `AGENTS.override.md` state working-process rules only, and none describes this code. Covered.
   - The diff changes no stencil. Not applicable.

5. Commit message, `6c2f51f5`
   - "Add Quantity.ValueIn and use it in Pipe.From" matches the diff and the goal. It makes no measurement or agreement claim, and no departure needs a trailer. Covered.

**Findings:** none. No member of the affected set is left wrong.

**Tool calls:** none; the inherited context held the whole set.
