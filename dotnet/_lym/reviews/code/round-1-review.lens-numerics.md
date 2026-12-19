```yaml
lens: numerics
outcome: reported
```

Task: numerics-lens review of the `Quantity.IsNegative` diff.

**Functions and cases run, each with its result:**

- `Quantity.IsNegative` (`dotnet/src/LymCsharp.Units/Quantity.cs:40`, `Value < 0.0`):
  - `-1.5` → true. Correct.
  - `-1e-12` → true. Correct: the goal asks for "below zero" with no tolerance, so the exact comparison is right.
  - `0.0` → false. Correct.
  - `-0.0` → false. Correct: IEEE 754 compares `-0.0 < 0.0` as false, so the goal's "false for … negative zero" holds with no special case.
  - `1.5` → false. Correct.
  - `NaN` → false. Correct, and consistent with `IsZero` (`Quantity.cs:37`, `NaN == 0.0` is false): a NaN quantity is neither zero nor negative, and both members treat it the same way.
  - `-Infinity` → true; `+Infinity` → false. Correct.
  - Any unit → the result reads only `Value`, so the unit plays no part, as the goal's "whatever the unit" asks. Nothing is converted, so there is no unit mixing and no precision loss.
- `IsZero` and `IsNegative` together: both compare exactly. Every finite non-NaN value lands in exactly one of zero, negative or positive, so the two members do not contradict each other. For example, `IsZero` says `-1e-12` is not zero (`QuantityTests.cs:77`) and `IsNegative` says it is negative (`QuantityTests.cs:85`).
- `IsNegativeHoldsOnlyForAValueBelowZero` (`dotnet/tests/LymCsharp.Units.Tests/QuantityTests.cs:83-91`):
  - The `[TestCase(-0.0, false)]` row: C# constant folding keeps the sign of `-0.0`, and an attribute argument stores the double's bit pattern, so the row does test negative zero. The existing `IsZero` row at `QuantityTests.cs:75` relies on the same thing.
  - Expected values are literals, not derived from the code under test.
  - It compares a `bool`, so no float tolerance is needed.
- Physical range: the diff adds a read-only sign check. It accepts no new value and builds no quantity, so it lets in no value outside a physical range. The repository holds no rule asking for guards here, and the goal asks for none.

**Findings:** none.

**Tool calls:** none. The reading manifest already held both diff pieces, the whole of `Quantity.cs` and `QuantityTests.cs`, and the goal.

**Throwaway repositories created:** none.
