# Map a Quantity to a flat record with a generated mapper

A `Quantity` holds its unit as an `IUnit` object, which does not serialise.
`LymCsharp.Units` now has `QuantityRecord`, a flat record of the value and the unit's symbol,
and `QuantityMapper.ToRecord`, an extension method that maps a `Quantity` to it.
The value stays in the unit the quantity already has.

Mapperly's source generator writes the body of `ToRecord` at build time.
`LymCsharp.Units` references `Riok.Mapperly` 4.3.1 for this, so a restore now needs that package from nuget.org.

## Design decisions

- The package reference has `PrivateAssets="all"` and `ExcludeAssets="runtime"`:
  projects that reference `LymCsharp.Units` do not get the package, and its assembly is not copied to the output.
- The symbol property is named `UnitSymbol`, which Mapperly fills from `Unit.Symbol` by its naming convention,
  so the mapper needs no mapping attribute.
- The mapper sets `RequiredMappingStrategy.Target`:
  every property of the record must be mapped,
  while members of `Quantity` the record leaves out, such as `IsZero`, need no ignore attribute.

## Tests

The new test class `QuantityMapperTests` has one table test, `ToRecordKeepsTheValueAndTheUnitsSymbol`,
with a pressure, a length and a flow quantity.
No earlier test covers the mapping, since the mapper is new.

## Merge danger

**Door:** two-way
**Blast radius:** units
