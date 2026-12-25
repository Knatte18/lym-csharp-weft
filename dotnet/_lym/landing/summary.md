# Add the flow unit m3/h

Pipe flow is often quoted in cubic metres per hour.
This adds `UnitCatalog.CubicMetrePerHour`, symbol `m3/h`, with a factor of `1.0 / 3600.0` to `m3/s`,
and lists it in the catalog so that `UnitRegistry` finds it by symbol and among the flow units.

The tests cover the conversion from `m3/h` to `l/s`, looked up by symbol, and the new number of flow units.

## Merge danger

**Door:** two-way
**Blast radius:** units
