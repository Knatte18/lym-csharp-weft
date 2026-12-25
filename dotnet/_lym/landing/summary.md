# Manage package versions centrally, with lock files; NUnit 4.6.1

Each test project named its package versions itself, and nothing recorded the versions a restore resolved.

- `dotnet/Directory.Packages.props` turns on central package management and holds every package version of the solution.
  Project files now reference packages without a version.
- `dotnet/Directory.Build.props` sets `RestorePackagesWithLockFile`, and each project's `packages.lock.json` is committed.
- `NUnit` goes from `4.3.2` to `4.6.1`.
  `Microsoft.NET.Test.Sdk` and `NUnit3TestAdapter` keep their versions.
- The README says where versions stand, and to run `dotnet restore` and commit the changed lock files
  after a change to a package or a project reference.

Locked mode (`RestoreLockedMode`) is not turned on,
so a restore that finds a lock file out of date rewrites it instead of failing.

## Merge danger

**Door:** two-way
**Blast radius:** build
