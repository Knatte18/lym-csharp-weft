```yaml
lens: numerics
outcome: reported
```

Task: numerics lens review of the `Quantity.IsZero` diff.

**Checked**

- **`Value == 0.0` (`src/LymCsharp.Units/Quantity.cs:37`): correct.** The Goal asks for "true when the quantity value is zero", and exact comparison is that predicate. A tolerance would depend on the unit's scale, since 1e-12 bar is 1e-7 Pa.
- **Boundary values: correct.**
  - `0.0` and `-0.0` give true, because IEEE equality treats them as equal. This matches the comment's "negative zero included".
  - `double.Epsilon`, `NaN` and both infinities give false.
  - `default(Quantity)` has value 0 and a null unit. It gives true without dereferencing `Unit`.
- **Independence from the unit: holds.** `IsZero` never reads `Unit`. Every `UnitCatalog` unit is a `LinearUnit` with a finite nonzero factor and no offset, so zero in one unit is zero in all of them.
- **Conversion underflow: not a defect.** A subnormal value converted to a larger unit can underflow to 0, so `IsZero` could differ before and after `ConvertTo`. That comes from the existing conversion code at magnitudes with no physical meaning here, and the comment does not claim invariance under conversion.
- **Casts, arithmetic and overflow: none added.**
- **Physical range: not affected.** The property accepts no new input.
- **Test values (`tests/LymCsharp.Units.Tests/QuantityTests.cs:74-81`): sound.** In C#, `-0.0` is a double literal that keeps its sign, so the second row does exercise negative zero. `-1e-12` is a normal double, and the row would catch a tolerance wider than 1e-12. The expected values are literals.

**Findings**

None.

**Tool calls**

None. The inherited context covered everything the lens needed, and I created no throwaway repository. I ran no code; the results above come from reading it.
