# Move the slow units test into its own test project

`EveryUnitRoundTripsAcrossManyValues` moves from `LymCsharp.Units.Tests` into a new NUnit project,
`dotnet/tests/LymCsharp.Units.SlowTests`, so that the slow round-trip test stands apart from the other unit tests.

The new project is part of `LymCsharp.sln` and uses the same NUnit package references and versions as the other test projects.
The test body is unchanged and keeps its `Slow` category.

A `dotnet test` of the whole solution with no filter still runs the test, since the new project belongs to the solution.

## Merge danger

**Door:** two-way
**Blast radius:** tests
