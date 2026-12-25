```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code the diff changes (lens code-correctness), by stepping through it by hand; I ran no build or test.

**Cases run**

- `UnitCatalog.CubicMetrePerHour` (`UnitCatalog.cs:17`), `ToBase`:
  - 36 → 36 × (1.0/3600.0) = 0.01 m3/s. Both operands are doubles, so there is no integer division. Correct.
  - 0 → 0, and a negative value keeps its sign. Correct.
- `CubicMetrePerHour.FromBase`: 0.01 / (1/3600) = 36, and 0 → 0. The factor is not zero, so there is no division by zero. Correct.
- `UnitCatalog.All` (`UnitCatalog.cs:21-26`): the static fields are initialised in textual order, and `CubicMetrePerHour` at line 17 comes before `All`, so the entry is not null. Correct.
- `UnitRegistry.Find` / `TryFind` with the new entry:
  - `"m3/h"` → the new unit. Correct.
  - `"M3/H"` → the new unit, because the comparison ignores case. No other symbol equals it that way. Correct.
  - `""` or `"m3/x"` → no match, so `KeyNotFoundException` as before. Correct.
- `UnitRegistry.For(Dimension.Flow)`: returns m3/s, m3/h, l/s and l/min, which is 4 and matches `UnitRegistryTests.cs:31`. Correct.
- `Quantity.Parse("36 m3/h")`: splits at the space into 36 and the new unit. Correct.
- `ConvertTo` from m3/h to a pressure unit: the dimensions differ, so it throws `InvalidOperationException` as before. Correct.
- `FlowToLitrePerSecond` (`QuantityTests.cs:42-49`):
  - (60, l/min) → 60 × 0.001/60 / 0.001 = 1.0, within 1e-9. Correct.
  - (36, m3/h) → 0.01 / 0.001 = 10.0, within 1e-9. Correct.
  - If the lookup fails, `Find` throws and the test fails, so the error is not hidden. Correct.

**Findings**

None.

**Tool calls**

None made. No throwaway repository created.
