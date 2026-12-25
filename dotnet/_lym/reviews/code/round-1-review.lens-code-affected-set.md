```yaml
lens: code-affected-set
outcome: reported
```

Task: lens `code-affected-set`, meaning what the diff's changes force outside the lines it touches.

**Affected sets**

1. **Central package management on (`Directory.Packages.props`)**
   - Every `PackageReference` in the solution is in the four test projects. All 12 references lost their `Version`, and each has a matching `PackageVersion`. Covered.
   - The four `src` projects have no package references. Covered.
   - No `VersionOverride` exists on this branch, and `main` is at the merge base, so no package has arrived from the parent. Covered.
   - Three unmerged branches still carry versions in `src` project files: `bounded-friction-cache`, `quantity-record-mapper` and `sqlite-solution-store`. The goal handles these only when this change meets them, so this is not a defect.
2. **`RestorePackagesWithLockFile` on**
   - The property applies to all eight projects, and all eight `packages.lock.json` files are committed. `dotnet restore --locked-mode` exits 0 and leaves the tree clean. Covered.
   - What makes a lock file change is package versions, package references and the `ProjectReference` graph. The README rule names only packages. Not covered, see finding 1.
3. **`NUnit` 4.3.2 to 4.6.1**
   - Readers are the four test projects, their four lock files and the test sources. No doc or source on the branch still names 4.3.2. Tier0 passed 149 tests and tier1 passed 3, with no test source changed. Covered.
4. **`README.md`, two added lines**
   - "never in a project file" is true of all eight projects. The restore sentence is incomplete, see finding 1.
5. **Rule documents, stencils and commit message**
   - The repository root and `dotnet/` have no `PATTERN.md`, no tracked `CLAUDE.md` exists, no PATTERN changes are declared, and the diff touches no stencil.
   - The one commit has no trailers and needs none. Its statements match the diff.

**Findings**

1. **LOW, class `consistency`, `README.md:14`**
   - **Summary:** The README asks for a restore and a lock file commit only "After a change to a package", but adding or removing a `ProjectReference` changes the lock files too.
   - **Evidence:**
     - `dotnet/src/LymCsharp.Regression/packages.lock.json:5-19` records only project references and their dependencies, for a project with no packages.
     - `dotnet/tests/LymCsharp.Regression.Tests/packages.lock.json:98-124` records the transitive project graph, so a reference change in `src` also reaches the lock files of dependent test projects.
   - **Effect:** A contributor who follows the sentence leaves stale lock files committed. The next plain restore then rewrites them as unrelated changes, and a `--locked-mode` restore fails.
   - **Fix:** Say "After a change to a package or a project reference, run `dotnet restore` and commit the `packages.lock.json` files it changes."
   - **Not driven:** I did not run a reference change. The finding rests on the committed lock file contents.

Tool calls: none. Throwaway repositories created: none.
