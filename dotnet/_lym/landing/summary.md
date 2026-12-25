# Store pipe flow results in SQLite

Pipe flow results could be printed but not kept.
This adds `PipeFlowSolutionStore` to `LymCsharp.Reporting`, which saves each `PipeFlowSolution` under a name in an SQLite database:

- `Save(name, solution)` writes a result and replaces one already saved under the same name.
- `Find(name)` returns the saved result, or `null` when there is none.

`LymCsharp.Reporting` now references `Microsoft.Data.Sqlite` 10.0.16, which brings a native SQLite library with it.
The README's line on `LymCsharp.Reporting` mentions the store.
Tests in `LymCsharp.Hydraulics.Tests` run it against an in-memory database.

Design points for review:

- A store is made from a connection string, holds one open connection until disposed and creates its table when missing.
  An in-memory database therefore lives as long as its store.
- Names are case-sensitive.
- The flow regime is stored as its `FlowRegime` member name,
  so renaming a member would make results saved under the old name fail to load.
- No number in a saved result may be NaN: `Microsoft.Data.Sqlite` refuses it.

## Merge danger

**Door:** two-way
**Blast radius:** Reporting
