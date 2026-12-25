```yaml
lens: numerics
outcome: reported
```

Task: numerics lens over `dd08107..5c2eec6`.

**List**
- **Changed arithmetic, comparisons, casts, unit conversions or physical ranges:** none. The diff touches only props, csproj, lock files and `README.md`; no `.cs` file changes.
- **Indirect numeric effect:** the NUnit raise could change how the tests compare floating-point values, such as `Is.EqualTo(value).Within(1e-6)` at `dotnet/tests/LymCsharp.Units.SlowTests/UnitRegistryTests.cs:20`. No test source or tolerance changed. On 4.6.1, tier0 passed 149 tests (39 + 79 + 31) and tier1 passed 3, with none failed or skipped. I did not compare the source of NUnit's tolerance code between the two versions.

**Numerics findings:** none.

**Noticed outside the emphasis**
- **Severity:** LOW. **Class:** `consistency`. **Location:** `README.md:14`.
  - **Summary:** The README asks for a restore and a lock file commit only "After a change to a package", but a changed `ProjectReference` also changes lock files. A contributor following the sentence can leave committed lock files stale, and `dotnet restore --locked-mode` would then fail.
  - **Evidence:** `dotnet/src/LymCsharp.Reporting/packages.lock.json:5-13` holds only `Project` entries, which come from the references in `dotnet/src/LymCsharp.Reporting/LymCsharp.Reporting.csproj:3-4`; that project has no package. The effect is also transitive: `dotnet/tests/LymCsharp.Regression.Tests/packages.lock.json` lists the dependencies of `lymcsharp.regression`, `lymcsharp.reporting` and `lymcsharp.hydraulics`.
  - **Fix:** Name both cases, such as "After a change to a package or a project reference, run `dotnet restore` and commit the `packages.lock.json` files it changes."
  - **Not driven:** I inferred this from the lock file contents and did not edit a reference to watch the restore.

**Tool calls:** none. **Throwaway repositories:** none.
