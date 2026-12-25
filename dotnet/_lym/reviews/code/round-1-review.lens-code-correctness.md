```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `dd08107..5c2eec6`. The diff changes no C# function or branch, so the list covers the MSBuild and NuGet settings and the lock files.

**List**

1. `dotnet/Directory.Packages.props`, `ManagePackageVersionsCentrally`
   - Normal case, a versionless `PackageReference` to `NUnit` in `LymCsharp.Units.Tests`: resolves to 4.6.1. Correct.
   - Empty case, `LymCsharp.Units` with no package references: restores with `"net10.0": {}`. Correct.
   - Failure case, a project file that still carries a `Version`: by NuGet's documented behaviour, restore fails with an error (NU1008) and does not ignore the version. I did not run this. Correct.
2. `PackageVersion` entries
   - Each of the three referenced packages has exactly one entry, and no entry is unused. Correct.
3. `dotnet/Directory.Build.props`, `RestorePackagesWithLockFile`
   - All eight projects lie under `dotnet/`, so all inherit it, and all eight have a lock file. Correct.
   - Failure case, a lock file that does not match under `--locked-mode`: restore would fail. With the committed files it exits 0. Correct.
4. The four test `.csproj` edits
   - Only the `Version` attributes are gone, and no `VersionOverride` is present. Correct.
5. Lock files, `Project` entries against the `ProjectReference` graph
   - `Units`: none. `Hydraulics`: units. `Reporting`: hydraulics, units. `Regression`: hydraulics, reporting, units. Correct.
   - `Units.Tests` and `Units.SlowTests`: units. Correct.
   - `Hydraulics.Tests`: hydraulics, reporting, units. Correct.
   - `Regression.Tests`: regression, and transitively hydraulics, reporting, units. Correct.
6. Lock files, package entries
   - Boundary case, `VSTestBridge` asks for `Microsoft.TestPlatform.ObjectModel` 17.12.0 while `TestHost` asks for 17.14.1: the lock files resolve 17.14.1, as the base does. Correct.
   - Every resolved version except `NUnit` equals the one in the `main` worktree's `project.assets.json`. Correct.
7. `NUnit` 4.6.1 at run time
   - tier0 has 149 tests passed (39, 79 and 31), from an earlier run on this same tree. tier1 has 3 slow tests passed (2 and 1), run in this session. None failed or were skipped. Correct.

**Findings:** none.

**Tool calls:** none.
