## Goal

```markdown
Pipe flow results can be printed but not kept. Add a small store that saves them in an SQLite database.

- Reference the NuGet package `Microsoft.Data.Sqlite`, version `10.0.16`, in `src/LymCsharp.Reporting/LymCsharp.Reporting.csproj`.
- Add the class `PipeFlowSolutionStore` to `LymCsharp.Reporting`, made from a connection string.
  It opens one connection, creates its table when it is missing, and is disposable.
- `Save(string name, PipeFlowSolution solution)` writes a solution under a name and replaces one saved under the same name.
- `Find(string name)` returns the saved `PipeFlowSolution`, or `null` when there is none.
- Add tests in `tests/LymCsharp.Hydraulics.Tests` that run against a real in-memory database, `Data Source=:memory:`, so they call into the native SQLite library:
  a saved solution reads back equal, saving again under the same name replaces it, and an unknown name gives `null`.

The package may be missing from this machine's package folder; `dotnet restore` fetches it from nuget.org.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
