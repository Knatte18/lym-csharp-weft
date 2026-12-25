# Store pipe flow results in SQLite

Pipe flow results could be printed but not kept.
`LymCsharp.Reporting` now has `PipeFlowSolutionStore`, which saves them in an SQLite database.

- The constructor takes a connection string, opens one connection and creates the table `pipe_flow_solution` when it is missing.
  Disposing the store closes the connection.
- `Save(name, solution)` writes a solution under a name and replaces one saved under the same name.
- `Find(name)` returns the saved `PipeFlowSolution`, or `null` when there is none.

`LymCsharp.Reporting` now references `Microsoft.Data.Sqlite` 10.0.16, which brings the native SQLite library with it.
Projects that reference `LymCsharp.Reporting` get both.

## Design decisions

- The flow regime is stored by its name, not its number, so reordering `FlowRegime` leaves saved rows readable.
  Renaming a member does not.
- Names are case-sensitive, as SQLite compares text by default.
- The other values are stored as SQLite `REAL`, an 8-byte float, so a `double` reads back unchanged.
  SQLite has no NaN, so a solution that holds one cannot be saved.

## Tests

`PipeFlowSolutionStoreTests` is a new file with one test, `FindReturnsTheSolutionLastSavedUnderTheName`.
It runs against a real in-memory database and covers reading back, replacing, and an unknown name.
No earlier test covered storage.

## Merge danger

**Door:** two-way
**Blast radius:** reporting
