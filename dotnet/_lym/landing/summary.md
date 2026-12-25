# Add the flow unit CubicMetrePerHour (m3/h)

Pipe flow is often quoted in cubic metres per hour, which the unit catalog lacked.
`UnitCatalog` now holds `CubicMetrePerHour`, symbol `m3/h`, defined as 1/3600 of a cubic metre per second.
It is listed in `UnitCatalog.All`, so `UnitRegistry` finds it by symbol,
`UnitRegistry.For(Dimension.Flow)` returns it, and `Quantity.Parse` reads texts such as `36 m3/h`.

The test `LitrePerMinuteToLitrePerSecond` is now the table test `FlowToLitrePerSecond`.
It looks each unit up by symbol, so its `m3/h` row checks both the lookup and the conversion factor.
The expected number of flow units in `ListsUnitsPerDimension` goes from 3 to 4.

The tests were not run by hand for this change.

## Merge danger

**Door:** two-way
**Blast radius:** units
