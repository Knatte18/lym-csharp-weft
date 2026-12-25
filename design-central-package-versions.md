# Manage package versions centrally, with lock files

`central-package-versions` · Task · enhancement · running · Code-Burler-Review

Every test project names its package versions itself, and nothing pins the versions a restore resolves.

- Add `Directory.Packages.props` beside `LymCsharp.sln`, turn on central package management there, and move every package version of the solution into it.
  No project file names a version afterwards.
- Turn on lock files for every project, with `RestorePackagesWithLockFile` in `Directory.Build.props`, and commit the `packages.lock.json` each restore writes.
- Raise `NUnit` from `4.3.2` to `4.6.1`, and change nothing else about the versions.
- All existing tests still pass, with no test changed unless the new version requires it.

Another change may land first and add a package to a project file.
When this one meets it, move that package's version into `Directory.Packages.props` too and write the lock files again.

The new version may be missing from this machine's package folder; `dotnet restore` fetches it from nuget.org.
