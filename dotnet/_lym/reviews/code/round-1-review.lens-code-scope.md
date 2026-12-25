```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the decision record, lens code-scope.

**Decisions** (the record alone is the answer key; it has no `Added after Discussion` entries)

- G1: add the test project `dotnet/tests/LymCsharp.Units.SlowTests` to `LymCsharp.sln`.
- G2: give it the same NUnit package references and versions as the other test projects.
- G3: move `EveryUnitRoundTripsAcrossManyValues` from `UnitRegistryTests.cs` into it.
- G4: keep its `Slow` category.

**Per change**

1. `LymCsharp.sln`, project entry, 12 configuration rows and nesting under `tests`: traces to G1.
2. `LymCsharp.Units.SlowTests.csproj`, new file: traces to G1 and G2. The `Using` item, the two properties and the `LymCsharp.Units` project reference are forced by G3 and match `LymCsharp.Units.Tests.csproj`.
3. `LymCsharp.Units.SlowTests/UnitRegistryTests.cs`, new file with the moved test: traces to G3 and G4. The class, namespace and `using` are forced by the move. The header comment on line 1 is forced by the `scribe:csharp-code` file header rule for a new file.
4. `LymCsharp.Units.Tests/UnitRegistryTests.cs`, test removed: traces to G3.

No change traces to none.

**Per decision**

- G1: built by changes 1 and 2.
- G2: built by change 2. `Microsoft.NET.Test.Sdk` 17.14.1, `NUnit` 4.3.2 and `NUnit3TestAdapter` 5.0.0 equal those in the other three test projects.
- G3: built by changes 3 and 4. The removed and added bodies are identical in the diff, and no copy stays behind.
- G4: built by change 3, `[Category("Slow")]` at line 10 of the new file.

No decision is left unbuilt.

**Findings**

None.

**Tool calls**

None made. No throwaway repository created.
