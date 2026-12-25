# Move the slow units test into its own test project

The new NUnit project `tests/LymCsharp.Units.SlowTests` holds `EveryUnitRoundTripsAcrossManyValues`, moved out of `LymCsharp.Units.Tests`.
Running `LymCsharp.Units.Tests` alone no longer runs the slow round trip, with or without a category filter.
A `dotnet test` on `LymCsharp.sln` still includes it, since the solution lists the new project.

The test body is unchanged and keeps `[Category("Slow")]`, so existing category filters select or exclude it as before.
The project uses the same NUnit, adapter and test SDK versions as the other test projects, and references only `LymCsharp.Units`.

## Design decisions

- The test's class is still named `UnitRegistryTests`, now in the namespace `LymCsharp.Units.SlowTests`.
  A filter on the full name `LymCsharp.Units.Tests.UnitRegistryTests.EveryUnitRoundTripsAcrossManyValues` no longer matches.
- The slow tests in `LymCsharp.Hydraulics.Tests` stay where they are.

## Tests

`tests/LymCsharp.Units.SlowTests/UnitRegistryTests.cs` is a new test file, but it adds no new test: it holds only the moved one.
The solution builds without warnings.
The moved test was not run separately; run it with `dotnet test tests/LymCsharp.Units.SlowTests` from `dotnet/`.

## Merge danger

**Door:** two-way
**Blast radius:** tests
