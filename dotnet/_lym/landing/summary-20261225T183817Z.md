# Add Quantity.ValueIn and use it in Pipe.From

`Quantity` in `LymCsharp.Units` gains `double ValueIn(IUnit target)`, which returns the value of the quantity in the target unit.
Callers that need only the number no longer write `ConvertTo(...).Value`.
`Pipe.From` in `LymCsharp.Hydraulics` uses it for the diameter, the length and the roughness, and its results are unchanged.

## Design decisions

- `ValueIn` delegates to `ConvertTo`, so both share one dimension check:
  a target of another dimension throws the same `InvalidOperationException`.
- `PipeFlow` still reads `ConvertTo(...).Value` once for the flow.
  This change covers only `Pipe.From`.
- The existing tests for bar to kilopascal and for converting across dimensions now also assert `ValueIn`.
  No new test function is added.

## Merge danger

**Door:** two-way
**Blast radius:** units
