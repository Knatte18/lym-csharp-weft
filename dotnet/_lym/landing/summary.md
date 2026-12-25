# Add Quantity.ValueIn and use it in Pipe.From

Adds `double Quantity.ValueIn(IUnit target)` to `LymCsharp.Units`.
It returns the value of the quantity in `target`, for callers that need only the number.
It goes through `ConvertTo`, so the dimension check is the same.

`Pipe.From` in `LymCsharp.Hydraulics` now uses it in place of its three `ConvertTo(...).Value` reads, and gains a doc comment.

In `QuantityTests`, `BarToKilopascal` and `ConvertingAcrossDimensionsThrows` now assert `ValueIn` alongside `ConvertTo`.

## Merge danger

**Door:** two-way
**Blast radius:** units
