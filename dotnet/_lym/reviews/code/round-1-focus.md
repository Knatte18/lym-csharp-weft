---
round: 1
focus:
  - "dotnet/tests/LymCsharp.Units.SlowTests/LymCsharp.Units.SlowTests.csproj against every other test csproj under dotnet/tests and dotnet/Directory.Build.props: do the NUnit package references, versions, properties, usings and project references match what the goal asks?"
  - "dotnet/LymCsharp.sln: is the new project entry complete and consistent with the other test projects (project type, configuration rows, solution folder nesting)?"
  - "The moved EveryUnitRoundTripsAcrossManyValues: does the new file keep the body and the Slow category unchanged, and does it still have every using and reference it needs? Does anything left in LymCsharp.Units.Tests/UnitRegistryTests.cs become unused or stale?"
  - "Test selection: check the repository's gate and tier configuration and any docs or scripts that name test projects or the Slow category. Is the moved test still run or excluded on the same tiers as before, and does any list of test projects need the new one?"
  - "New file header and namespace in the slow project: do they follow the repository's comment convention and the layout of the other test projects?"
---

Seed focus only. The diff is one commit: a new test project, its solution entry and one test moved into it.
