```yaml
lens: numerics
outcome: reported
```

Task: numerics lens review of the `Quantity.ValueIn` diff.

**Checked**
- **Precision, `ValueIn`** (`src/LymCsharp.Units/Quantity.cs:56`): it returns `ConvertTo(target).Value`, the same `target.FromBase(Unit.ToBase(Value))` arithmetic. There is no cast, no added rounding step and no precision change. Correct.
- **Overflow and non-finite values, `ValueIn`**: an infinite, NaN or overflowing value passes through exactly as in `ConvertTo`. The diff adds no new case. Correct.
- **Dimension check, `ValueIn`**: bar to metre throws `InvalidOperationException` in `ConvertTo` before any arithmetic. Correct.
- **Units, `Pipe.From`** (`src/LymCsharp.Hydraulics/Pipe.cs:14-16`): all three reads use `UnitCatalog.Metre`, matching the `DiameterMetres`, `LengthMetres` and `RoughnessMetres` parameters in order. For example, 100 mm becomes 100 × 0.001 / 1.0 = 0.1 m. The results are bit-identical to the base version. Correct.
- **Physical range, `Pipe.From`**: a zero or negative diameter is accepted, as at the review base. The diff does not change this, and the code-quality rules ask for no guard against wrong use. Not a finding.
- **Floating-point comparison, tests** (`tests/LymCsharp.Units.Tests/QuantityTests.cs:17-18`): both assertions use `Within(1e-9)` against literal expected values of at most 250. The tolerance is the same as at the base, and well above double rounding error at that size. Correct.
- **`==` on floating-point values**: the diff adds none.

**Findings**

None.

**Tool calls**

None made, and no throwaway repository created.
