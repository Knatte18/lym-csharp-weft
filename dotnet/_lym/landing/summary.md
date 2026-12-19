# Add Quantity.IsNegative

`Quantity` gains an `IsNegative` property, the counterpart of `IsZero`.
It is true when `Value` is below zero, whatever the unit, and false for zero and negative zero.
It compares `Value < 0.0` and does no unit conversion, so the sign does not depend on the unit.
A NaN value gives false, since NaN compares false against zero.

`QuantityTests` gains one parameterised test, `IsNegativeHoldsOnlyForAValueBelowZero`.
Its cases are -1.5, -1e-12, 0.0, -0.0 and 1.5, all in psi.

## Merge danger

**Door:** two-way
**Blast radius:** Quantity
