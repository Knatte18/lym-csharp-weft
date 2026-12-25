---
round: 1
focus:
  - "Lock files (all eight `packages.lock.json`): does each match what a restore of the committed tree writes, including the `Project` entries against the `ProjectReference` graph of its csproj, both directly and transitively?"
  - "Version scope: apart from NUnit 4.3.2 to 4.6.1, did any direct or transitive resolved version change against what the base commit's project files resolve?"
  - "Central management completeness: does any project, props or targets file in the solution still name a package version, and has a package arrived from the parent branch that `dotnet/Directory.Packages.props` and the lock files do not yet reflect?"
  - "README.md, the two added sentences: do they tell a contributor every case in which the lock files must be written again and committed, and is each sentence true of the committed setup?"
  - "NUnit raise: is there evidence that all existing tests, the `Slow`-category ones in `LymCsharp.Units.SlowTests` included, pass on 4.6.1?"
---

The diff is one commit: a new `Directory.Packages.props`, one property in `Directory.Build.props`, version attributes removed from four test projects, eight lock files and two README lines.
