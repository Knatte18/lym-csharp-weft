```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points of the board entry.

**Decisions** (decision record alone; it has no `Added after Discussion` entries)
- G1: add `CubicMetrePerHour`, symbol `m3/h`, to `UnitCatalog`.
- G2: `UnitRegistry` finds it.

**Per change**
- C1, `UnitCatalog.cs:17`, new `CubicMetrePerHour` field with symbol `m3/h`: traces to G1.
- C2, `UnitCatalog.cs:25`, the unit added to `All`: traces to G2, since `UnitRegistry.TryFind` and `For` read only `UnitCatalog.All` (`UnitRegistry.cs:8`, `UnitRegistry.cs:20`).
- C3, `UnitRegistryTests.cs:31`, flow count 3 to 4: forced by C2, which makes the old count stale.
- C4, `QuantityTests.cs:42-49`, `LitrePerMinuteToLitrePerSecond` becomes the table test `FlowToLitrePerSecond`, with an `m3/h` row and lookup by symbol: test coverage of G1 and G2. The rename and the new parameters follow from folding the new case into the existing test. The `l/min` row keeps the old input, expected value and tolerance, so nothing unrelated is changed.

**Per decision**
- G1: built by C1, tested by C4.
- G2: built by C2, tested by C3 and C4.

**Findings:** none. No change is unrequested, and no goal point is left unbuilt.

**Tool calls:** none. No throwaway repositories created.
