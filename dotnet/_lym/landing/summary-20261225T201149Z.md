# Manage package versions centrally, with lock files

Each test project named its own package versions, and nothing pinned the versions a restore resolves.

- `dotnet/Directory.Packages.props` turns on central package management and holds every package version of the solution.
  No project file names a version any more.
- `RestorePackagesWithLockFile` in `dotnet/Directory.Build.props` turns on lock files for every project,
  and each project's `packages.lock.json` is committed.
  The library projects reference no packages, so their lock files hold project references at most.
- `NUnit` goes from 4.3.2 to 4.6.1.
  `Microsoft.NET.Test.Sdk` and `NUnit3TestAdapter` keep their versions, and no test source changes.
- `README.md` says where versions stand and that a package change needs its lock files committed.

## Design decisions

- A plain `dotnet restore` rewrites a lock file that no longer matches the project files; it does not fail.
  `dotnet restore --locked-mode` fails instead, and passes with the committed files.
  Nothing in the repository turns that mode on.
- A branch that adds a package with a `Version` in a project file fails to restore once this lands.
  Its version moves to `Directory.Packages.props`, and the lock files are written again.

## Merge danger

**Door:** two-way
**Blast radius:** build
