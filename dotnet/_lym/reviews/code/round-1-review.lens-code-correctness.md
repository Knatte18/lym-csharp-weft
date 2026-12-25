```yaml
lens: code-correctness
outcome: reported
```

Task: check the correctness of the code the diff changes (lens code-correctness), read-only.

**List: each function or branch, the case run, the result**

The generated body of `ToRecord` is `new QuantityRecord(quantity.Value, quantity.Unit.Symbol)`. It has no branches.

- `ToRecord`, ordinary value: `Quantity(1.5, Bar)` gives `(1.5, "bar")`. Correct; the value is not converted (the base value would be 150000).
- `ToRecord`, negative value with a scaled unit: `Quantity(-20.0, Millimetre)` gives `(-20.0, "mm")`. Correct.
- `ToRecord`, boundary values 0.0, -0.0, NaN and the infinities: the `double` is copied unchanged. Correct.
- `ToRecord`, empty symbol: `new LinearUnit("", …)` gives `UnitSymbol == ""`, a faithful copy. Correct.
- `ToRecord`, null unit: `default(Quantity)` throws `NullReferenceException` at `quantity.Unit.Symbol`. This is not a defect. `Unit` is declared as non-nullable `IUnit`, so this is wrong use by the caller, and the existing `Quantity.ToString` and `ConvertTo` dereference `Unit` the same way (`Quantity.cs`).
- `ToRecord`, failure of a call it makes: the only calls are property getters and the record constructor. If a custom `IUnit.Symbol` throws, the exception passes through unwrapped, and no state is left behind. Correct.
- `QuantityRecord` constructor: a positional record that stores both arguments, with no logic. Correct.
- `QuantityMapper` at build time: the `--no-incremental` build gave 0 warnings and 0 errors, so there was no Mapperly diagnostic. Both target members are mapped.
- `QuantityMapper` at run time: `Riok.Mapperly` is absent from `LymCsharp.Units.dll`, from `deps.json` and from every `bin` directory searched. `ExcludeAssets="runtime"` therefore leaves no missing assembly to load. Correct.
- `ToRecordKeepsTheValueAndTheUnitsSymbol`, three rows: the expected values are literals. All three units have a factor other than 1, so a conversion to the base unit would fail every row, and so would a symbol taken from another member. Correct. I judged this by reading: the gate call in my context was carried from an earlier pass and ran no tests itself.

**Findings:** none.

**Tool calls:** none; the inherited context held everything the procedure needed. I created no throwaway repositories.
