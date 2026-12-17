```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the `Quantity.IsZero` diff.

**List: `Quantity.IsZero` (`src/LymCsharp.Units/Quantity.cs:37`), one expression, no branches, no calls, no error path.** Cases traced by reading, not run:

- `Value = 0.0`: `0.0 == 0.0` is true. Correct.
- `Value = -0.0`: IEEE equality treats the zeros as equal, so true. Correct, and it matches the doc comment.
- `Value = 1.5` and `-1e-12`: false. Correct.
- `Value = double.Epsilon` (smallest subnormal): nonzero, so false. Correct.
- `Value = NaN`: the comparison is false. Correct, since NaN is not zero.
- `Value = ±Infinity`: false. Correct.
- `default(Quantity)` (`Value` 0.0, `Unit` null): `IsZero` never reads `Unit`, so it returns true without throwing. Correct, and consistent with "whatever the unit".
- Equality, hashing and `ToString`: the computed property adds no backing field, so record equality and hashing are unchanged. `ToString` is overridden explicitly, so its output is unchanged.

**List: `IsZeroHoldsOnlyForAZeroValue` (`tests/LymCsharp.Units.Tests/QuantityTests.cs:74-81`).**

- Rows `0.0` and `-0.0` expect true. `-0.0` on a double literal is a real negative zero, so the row exercises what it claims. Correct.
- Rows `1.5` and `-1e-12` expect false. Correct; the second would fail if a tolerance above 1e-12 were introduced.

**Findings:** none.

**Tool calls:** none.
