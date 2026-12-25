# Add QuantityRecord and a generated mapper from Quantity

A `Quantity` holds its unit as an object, which does not serialise.
This adds a flat form of it to `LymCsharp.Units`:

- `QuantityRecord(double Value, string UnitSymbol)` holds the value and the symbol of its unit.
- `QuantityMapper.ToRecord` is an extension method on `Quantity` that returns the record.
  It keeps the value in the unit the quantity already has, without converting it.

Mapperly (`Riok.Mapperly` 4.3.1) generates the method body at build time.
The package reference has `PrivateAssets="all"` and `ExcludeAssets="runtime"`,
so it does not flow to projects that reference `LymCsharp.Units`.

The mapper requires only the record's members to be mapped (`RequiredMappingStrategy.Target`),
so members of `Quantity` that the record does not carry, such as `IsZero`, are left out on purpose.

`QuantityMapperTests` maps quantities of different units and checks the value and the symbol.

## Merge danger

**Door:** two-way
**Blast radius:** `LymCsharp.Units`
