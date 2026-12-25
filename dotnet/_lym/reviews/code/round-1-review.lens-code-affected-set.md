```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the m3/h diff forces outside the lines it touches.

**Affected set per change**

1. New field `UnitCatalog.CubicMetrePerHour` (`UnitCatalog.cs:17`)
   - Class summary "Bases: pascal, metre, cubic metre per second" (`UnitCatalog.cs:3`): still true, the base is unchanged. Covered.
   - `README.md` line on `LymCsharp.Units` ("unit conversion for pressure, length and flow"): lists dimensions, not units. Nothing to update.
   - No other file in `src`, `tests` or the README lists the flow units.

2. `UnitCatalog.All` gains a member (`UnitCatalog.cs:25`)
   - `UnitRegistry.TryFind`/`Find` (`UnitRegistry.cs:8`): takes the first match, ignoring case. `m3/h` equals no other symbol ignoring case, so no existing lookup changes. Covered.
   - `UnitRegistry.For` (`UnitRegistry.cs:20`): its only caller in the search is `ListsUnitsPerDimension`, whose Flow count is now 4, matching the four Flow entries. Covered.
   - `Quantity.Parse` (`Quantity.cs:70`): splits at the first space and `m3/h` has none, so it reads the unit. Covered.
   - `SymbolsAreUnique` and `EveryUnitRoundTripsAcrossManyValues` iterate `All`, so they include the new unit unedited. Covered.
   - `ResultFormatterTests.cs:33` calls `Find` with a pressure symbol. Unaffected.
   - `RegressionCases.cs` names its units directly and never iterates `All`, so the diff changes no regression output. Unaffected.
   - `OutputScrubber.cs:58`: the comment gives `m3/s` as an example of a digit glued to a letter; the 3 in `m3/h` is the same case. Unaffected.

3. Test `LitrePerMinuteToLitrePerSecond` renamed to `FlowToLitrePerSecond`
   - `m3/h` and `l/min` both resolve through `Find`. The inherited search shows no reference to the old method, though its pattern would only match the name through `LitrePer`, which it does. Covered.

4. Rule documents and commit message
   - The repository has no `PATTERN.md`, and the directive declares no PATTERN changes. No stencil is touched.
   - `CLAUDE.local.md` and `AGENTS.override.md` state working rules only; none describes units.
   - The commit message is one subject line, "Add the flow unit CubicMetrePerHour (m3/h)", with no trailer and no claim to check. It matches the diff.

**Findings:** none.

**Tool calls:** none; the inherited context held the whole set.
