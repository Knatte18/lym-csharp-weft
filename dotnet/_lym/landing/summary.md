# Add Quantity.IsZero, true for a zero value

`Quantity` gains a public `IsZero` property that is true when `Value` is zero, whatever the unit.
It compares with `== 0.0`, so negative zero counts as zero and any nonzero value, however small, does not.

`QuantityTests.IsZeroHoldsOnlyForAZeroValue` covers it as one parameterized test, with rows for zero, negative zero, a positive value and a tiny negative value.

## Design decisions

- `IsZero` is an exact comparison, with no tolerance:
  a value that conversion rounding leaves near zero reads as nonzero.
  A caller that wants a tolerance compares `Value` itself.

## Merge danger

**Door:** two-way
**Blast radius:** units
