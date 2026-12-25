---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: README.md:14
    summary: "The README asks for a restore and a commit of the lock files only after a package change, but a changed ProjectReference changes the lock files too"
    fix: "In README.md line 14, replace the sentence with: After a change to a package or a project reference, run `dotnet restore` and commit the `packages.lock.json` files it changes."
    origin: lens:code-affected-set
---

The diff makes every change the board entry asks for, and one README sentence is incomplete.

### [LOW] README leaves out project references as a cause of lock file changes

**Location:** README.md:14

**Issue:** The sentence covers "a change to a package" only.
The lock files also record the `ProjectReference` graph:
`dotnet/src/LymCsharp.Reporting/packages.lock.json` holds nothing but `Project` entries, for a project with no package.
The graph is recorded transitively, so a reference added in `src` also reaches the lock files of the test projects that depend on it.
A contributor who follows the sentence can leave stale lock files committed.
The next plain restore then rewrites them as an unrelated change, and `dotnet restore --locked-mode` fails.
This rests on the contents of the committed files; no reference was changed to watch a restore.
The lens `numerics` reported the same defect.

## Focus answers

- **Lock files:** `dotnet restore --locked-mode LymCsharp.sln` exits 0, and later restores of each project left the tree clean.
  The `Project` entries of all eight files match the `ProjectReference` graph, direct and transitive.
- **Version scope:** only `NUnit` changed.
  Every other package version, transitive ones included, equals the one in the `project.assets.json` files of the `main` worktree, which is at the merge base.
- **Central management:** no project, props or targets file outside `Directory.Packages.props` names a package version, and there is no `VersionOverride`.
  `origin/main` is still at the merge base, so no package has arrived from the parent.
  The branches `bounded-friction-cache`, `quantity-record-mapper` and `sqlite-solution-store` each add a versioned package reference;
  whichever lands first triggers the entry's instruction to move that version and write the lock files again.
- **README:** both sentences are true of the committed setup; the second is incomplete, as F1 says.
- **NUnit 4.6.1:** all existing tests pass.
  The fast tier passed 149 tests, in an earlier run the gate reuses for this same tree.
  The slow tier ran in this round and passed 3 tests: 2 in `LymCsharp.Hydraulics.Tests` and 1 in `LymCsharp.Units.SlowTests`.
  No test source changed.
