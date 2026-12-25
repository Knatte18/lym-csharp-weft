```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the goal points of the decision record, and back (lens code-scope).

**Decisions.** The answer key is the decision record alone; it holds no `Added after Discussion` entries.
- G1: reference `Microsoft.Data.Sqlite` 10.0.16 in `LymCsharp.Reporting.csproj`.
- G2: class `PipeFlowSolutionStore` in `LymCsharp.Reporting`, made from a connection string; it opens one connection, creates its table when missing, and is disposable.
- G3: `Save(string name, PipeFlowSolution solution)` writes, and replaces under the same name.
- G4: `Find(string name)` returns the saved solution, or `null`.
- G5: tests in `tests/LymCsharp.Hydraulics.Tests` against `Data Source=:memory:`: reads back equal, replaces, unknown name gives `null`.

**Per change**
- `LymCsharp.Reporting.csproj:2-4`, package reference: G1.
- `PipeFlowSolutionStore.cs:13-25`, class, connection field and constructor: G2.
- `PipeFlowSolutionStore.cs:72-73`, `Dispose`: G2.
- `PipeFlowSolutionStore.cs:75-91`, `CreateTableWhenMissing`: G2.
- `PipeFlowSolutionStore.cs:27-44`, `Save`: G3.
- `PipeFlowSolutionStore.cs:46-70`, `Find`: G4.
- `PipeFlowSolutionStoreTests.cs:1-30`, one test: G5. Its `branch` entry, which shows that replacing one name leaves another alone, belongs to the same behaviour.
- `README.md:8`, library description: traces to no goal point directly, but is forced by G2, which made "formatting of calculation results" incomplete.
- Changes that trace to none: none.

**Per decision**
- G1: built by the package reference, at the exact version.
- G2: built by the constructor, `CreateTableWhenMissing` and `Dispose`.
- G3: built by `Save`, through `INSERT OR REPLACE` on the primary key `name`.
- G4: built by `Find`.
- G5: built by `FindReturnsTheSolutionLastSavedUnderTheName`, which uses the connection string asked for and asserts all three behaviours.
- Decisions no change builds: none.

The public surface is what the goal names: constructor, `Save`, `Find` and `Dispose`. There is no `Pattern-Departure:` trailer, and none is needed.

**Findings:** none.

**Tool calls:** none. No throwaway repository was created.
