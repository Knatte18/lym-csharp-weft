```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning everything outside the changed lines that the diff affects.

**List, per change**

1. **`Microsoft.Data.Sqlite` 10.0.16 added to `LymCsharp.Reporting.csproj`**
   - Projects that reference Reporting: `src/LymCsharp.Regression` and `tests/LymCsharp.Hydraulics.Tests`. Both get the package and its native library transitively and need no edit. Covered.
   - Version and build configuration: `Directory.Build.props` sets no central package versions, and the repository tracks no lock file or `nuget.config`. `LymCsharp.sln` already lists Reporting. Nothing to update.
   - No other project file read references an SQLite package, so I see no version conflict.
2. **New type `PipeFlowSolutionStore` (`Save`, `Find`, `Dispose`)**
   - Callers: only `PipeFlowSolutionStoreTests.cs`. The type is new, so no existing caller changes. Covered.
   - README: the Reporting bullet now names the store, and the Regression bullet and harness section stay true. Covered.
3. **New stored table `pipe_flow_solution`**
   - Writers and readers: `Save`, `Find` and `CreateTableWhenMissing` only. Their column names and order agree. Covered.
   - Types it depends on: `PipeFlowSolution` has five members, and all five are written and read. `FlowRegime` is stored by member name and parsed by member name. Covered.
   - Fixtures: none hold this table.
4. **Existing outputs**
   - `ResultFormatter`, `PipeFlowCalculator` and their tests are untouched, and the diff changes no output they assert. Covered.
5. **Rule documents**
   - The repository has no `PATTERN.md` and no tracked `CLAUDE.md`, and no PATTERN change is declared. Not applicable.
   - Stencil wording: the diff changes no stencil. Not applicable.
   - Names of the tooling: the lines the diff adds name none. The LoomYard mentions in the README were there before.
6. **Commit message**
   - It matches what the code does. It carries no trailer, and the diff needs none: it departs from no pattern, loosens no check and fixes no bug. Covered.

**Findings**

None.

**Tool calls**

None; the inherited context held the whole set.
