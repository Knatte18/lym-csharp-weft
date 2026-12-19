# Add Quantity.IsNegative

`Quantity` gains a public `IsNegative` property, true when its value is below zero in any unit.

The comparison is exact (`Value < 0.0`), with no tolerance, matching `IsZero`:
a value such as `-1e-12` is negative, while `0.0` and `-0.0` are not.
The unit plays no part, since every unit in the catalog is a linear factor with no offset, so the sign of the value is the sign of the quantity.

`QuantityTests` gains one table-driven test covering a negative value, a tiny negative value, zero, negative zero and a positive value.

## Merge danger

**Door:** two-way
**Blast radius:** units
