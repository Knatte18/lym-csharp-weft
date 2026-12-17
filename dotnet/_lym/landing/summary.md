# Add Quantity.IsZero

`Quantity` gains a public `IsZero` property that is true when the quantity's value is zero, whatever its unit.

## Design decisions

- `IsZero` compares `Value == 0.0` exactly, so negative zero counts as zero and a tiny nonzero value such as `-1e-12` does not.
  A tolerance would make the answer depend on the unit's scale, which the property has no basis to choose.
- One table-driven test, `QuantityTests.IsZeroHoldsOnlyForAZeroValue`, covers zero, negative zero, a positive value and a tiny negative value.

## Merge danger

**Door:** two-way
**Blast radius:** units
