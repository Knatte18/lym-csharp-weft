---
round: 1
focus:
  - "Quantity.cs IsNegative: does it satisfy the goal for zero, negative zero and any unit, and is NaN handling consistent with the neighbouring IsZero?"
  - "QuantityTests.cs: does the single new test cover the goal's cases (negative, zero, negative zero, positive) and match the style and naming of the IsZero test next to it, using one test as the goal asks?"
  - "Comment convention: does the new doc comment on IsNegative match the form of the IsZero summary comment?"
---

Small two-file diff; focus is on goal fit and consistency with the adjacent IsZero member and its test.
