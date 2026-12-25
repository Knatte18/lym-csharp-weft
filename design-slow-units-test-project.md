# Move the slow units test into its own test project

`slow-units-test-project` · Task · enhancement · running · Code-Burler-Review

Add the test project `dotnet/tests/LymCsharp.Units.SlowTests` to `LymCsharp.sln`, with the same NUnit package references and versions as the other test projects.

Move `EveryUnitRoundTripsAcrossManyValues` from `UnitRegistryTests.cs` into it, keeping its `Slow` category.