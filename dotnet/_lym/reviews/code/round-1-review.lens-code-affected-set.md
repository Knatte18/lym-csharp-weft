```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff forces outside its own lines (lens code-affected-set).

**Affected set per change**

1. New project `LymCsharp.Units.SlowTests`
   - `LymCsharp.sln`: project entry, all 12 configuration rows and nesting under `tests` are present. Covered.
   - `Directory.Build.props`: supplies the target framework, nullable and implicit usings to the new project as to its siblings. Covered.
   - Gate tiers 0, 1 and 2: each has `all_targets` set to `LymCsharp.sln`, so the solution entry brings the project in. No list of test projects needs an edit. Covered.
   - `README.md` lines 5-10: lists the libraries only and names no test project, so nothing is stale. Covered.
   - `InternalsVisibleTo`: `LymCsharp.Units.csproj` is empty, and the moved test uses only public members (`UnitCatalog.All`, `ToBase`, `FromBase`). Covered.

2. `EveryUnitRoundTripsAcrossManyValues` moved, full name changed
   - A search of all tracked files for the method name finds only the new definition; no script, doc or filter names the old full name. Covered.
   - Tier selection: `Category("Slow")` is kept, so `Category!=Slow` still excludes it and `Category=Slow` still selects it. Covered.
   - `README.md:12`, "slow tests carry `[Category("Slow")]`": still true, including for the two slow tests in `LymCsharp.Hydraulics.Tests`. Covered.

3. Test removed from `LymCsharp.Units.Tests/UnitRegistryTests.cs`
   - `using LymCsharp.Units;` is still used by the remaining tests, and no helper or field is orphaned. Covered.
   - The removed assertion is held in the new project with the same 1e-6 tolerance and the same 200,000 iterations, so no check is loosened. Covered.

4. Rule documents and commit message
   - No `PATTERN.md` is tracked and no PATTERN change is declared. Nothing to land.
   - No stencil is in the diff.
   - The commit message's claim, "unchanged and still in the Slow category", matches the diff. It has no trailers and needs none.

**Findings**

None.

**Tool calls**

None; the inherited context held everything the procedure needed. No throwaway repository was created.
