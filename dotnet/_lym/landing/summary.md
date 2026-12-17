# Add Quantity.IsZero

`Quantity` gains a public `IsZero` property, true when its value is zero in any unit.
`QuantityTests` covers positive zero, negative zero, a nonzero value and a tiny negative value.

The comparison is exact (`Value == 0.0`), with no tolerance:
a value such as `-1e-12` is not zero, and `-0.0` is.

## Merge danger

**Door:** two-way
**Blast radius:** units
