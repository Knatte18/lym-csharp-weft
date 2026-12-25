---
round: 1
focus:
  - "dotnet/src/LymCsharp.Units/UnitCatalog.cs: do the factor, symbol and dimension of CubicMetrePerHour fit the flow base (cubic metre per second), and is the unit in All so that UnitRegistry.Find and UnitRegistry.For return it, as the Goal asks?"
  - "dotnet/tests/LymCsharp.Units.Tests/QuantityTests.cs: LitrePerMinuteToLitrePerSecond became the parameterised FlowToLitrePerSecond, which resolves its source unit through UnitRegistry.Find. Does it still check what the old test checked, and does the m3/h case pin the new factor and the lookup at the stated tolerance?"
  - "Scope: is there a unit list, per-dimension count, doc comment or document outside the three changed files that enumerates the flow units and should now include m3/h?"
---

Seeded from the Goal of the decision record and the single commit in the review range.
The record's other sections are empty, so the Goal is the answer key.
