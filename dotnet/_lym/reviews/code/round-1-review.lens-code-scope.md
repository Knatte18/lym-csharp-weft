```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope — trace each change in the diff to a goal point of the board entry, and each goal point to a change.

**Goal points** (the decision record alone is the answer key; it has no `Added after Discussion` entries, and the board entry body matches `## Goal`):
- G1: Add `Quantity.IsNegative` to `dotnet/src/LymCsharp.Units/Quantity.cs`. It is true when the value is below zero, false for zero and negative zero, whatever the unit.
- G2: Add one test with cases to `QuantityTests.cs`.

**Changes:**
- C1: `dotnet/src/LymCsharp.Units/Quantity.cs:39-40` adds the `IsNegative` property with its `<summary>` doc. It traces to G1.
- C2: `dotnet/tests/LymCsharp.Units.Tests/QuantityTests.cs:83-91` adds one `[TestCase]` test, `IsNegativeHoldsOnlyForAValueBelowZero`, with rows for -1.5, -1e-12, 0.0, -0.0 and 1.5. It traces to G2.

**Coverage per goal point:**
- G1 is built by C1.
- G2 is built by C2.

**Findings:** none. Every change traces to a goal point, every goal point has a change, and the range adds nothing outside them. The diffstat covers 2 files and 13 insertions. Commit fb572d4 carries no `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. Everything needed was already in context: the decision record, the board entry body, both diff pieces, and the range log and diffstat.
