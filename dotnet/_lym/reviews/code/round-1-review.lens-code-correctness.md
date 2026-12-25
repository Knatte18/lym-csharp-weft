```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the `Quantity.ValueIn` / `Pipe.From` diff.

**List: function or branch, case run, result**

`Quantity.ValueIn` (`src/LymCsharp.Units/Quantity.cs:56`)
- Normal: `(2.5, Bar).ValueIn(Kilopascal)`. The dimensions match, `ToBase` gives 250000, `FromBase` divides by 1000 and gives 250. Correct.
- Zero: `(0.0, Bar).ValueIn(Kilopascal)` gives 0. Correct.
- Same unit: `(10, Metre).ValueIn(Metre)` gives 10 * 1.0 / 1.0 = 10. Correct.
- NaN or infinity: passes through the multiply and divide unchanged, the same as `ConvertTo(...).Value`. Correct.
- Dimension mismatch: `(1.0, Bar).ValueIn(Metre)`. `ConvertTo` throws `InvalidOperationException` with "Cannot convert Pressure to Length.", and `ValueIn` neither catches nor rewraps it. Correct.
- Null target, or `default(Quantity)` with a null `Unit`: `NullReferenceException` from the check in `ConvertTo` (`Quantity.cs:44`), the same as before. This is wrong use under the repository's nullable types, so no guard is due. Correct.

`Pipe.From` (`src/LymCsharp.Hydraulics/Pipe.cs:10`)
- Normal: 100 mm, 10 m, 0.045 mm gives about 0.1, 10 and 0.000045, in the constructor's order of diameter, length, roughness. Correct.
- Zero roughness: gives 0. Correct.
- Failure of any one call, such as a length given in bar: `InvalidOperationException` propagates before the `Pipe` is constructed, so no partial state is left. Evaluation order is the same as at the base. Correct.

Edited tests (`tests/LymCsharp.Units.Tests/QuantityTests.cs:10-20, 54-64`)
- `BarToKilopascal`: both assertions compare to the literal expected value with the original 1e-9 tolerance. Correct.
- `ConvertingAcrossDimensionsThrows`: each call has its own `Assert.Throws`, so neither can hide the other. Correct.

**Findings:** none.

These cases were traced by reading; I ran no build or test.

**Tool calls:** none. **Throwaway repositories:** none.
