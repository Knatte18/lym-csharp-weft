# Add Quantity.IsNegative

`Quantity` gains a public `IsNegative` property, true when its value is below zero in any unit.
Callers can test a quantity's sign without reaching into `Value`.

The comparison is exact (`Value < 0.0`), with no tolerance:
a value such as `-1e-12` is negative, and `0.0` and `-0.0` are not.
A `NaN` value is not negative either, since every comparison with `NaN` is false.

`QuantityTests` gains one table-driven test covering a negative value, a tiny negative value, zero, negative zero and a positive value.

## Merge danger

**Door:** two-way
**Blast radius:** units
