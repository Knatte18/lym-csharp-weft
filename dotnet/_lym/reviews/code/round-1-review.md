---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: dotnet/src/LymCsharp.Reporting/PipeFlowSolutionStore.cs:20
    summary: "When table creation fails, the constructor throws without disposing the connection it opened, and the caller has no store to dispose."
    fix: "In the constructor of PipeFlowSolutionStore, keep the assignment of connection first, then put connection.Open() and CreateTableWhenMissing() in a try block whose catch block calls connection.Dispose() and rethrows with a bare throw, so the original exception reaches the caller unchanged. Add no test for it."
  - id: F2
    severity: NIT
    class: consistency
    origin: handler
    location: dotnet/src/LymCsharp.Reporting/PipeFlowSolutionStore.cs:27
    summary: "The docstring of Save does not say that the solution must hold no NaN, a condition the caller must meet because the SQLite provider refuses NaN."
    fix: "Add one sentence to the summary of Save, such as: No number in the result may be NaN. State the condition only, not how the call fails, and add no guard and no test."
---

The diff builds every point of the decision record's Goal and nothing beyond it, apart from the README line the new class makes necessary.
I ran the `LymCsharp.Hydraulics.Tests` target afresh with `--no-carry`: 80 passed, 0 failed, 0 skipped.

### [LOW] The constructor leaks its connection when table creation fails

**Location:** `dotnet/src/LymCsharp.Reporting/PipeFlowSolutionStore.cs:20`

**Issue:** The constructor opens the connection and then runs `CREATE TABLE IF NOT EXISTS`.
That statement can fail on outside state after a successful open, such as a read-only database without the table or a file that is not a database.
The exception then leaves the constructor, no store is returned, and nothing disposes the open connection.
The database handle stays open until garbage collection.
This was judged by reading; no failing database was run.

### [NIT] `Save` does not state that NaN is not allowed

**Location:** `dotnet/src/LymCsharp.Reporting/PipeFlowSolutionStore.cs:27`

**Issue:** `scribe:code-quality` asks a docstring to say what the caller must provide.
`PipeFlowSolution` holds plain doubles, so its type admits NaN, but the provider assembly carries the refusal "Cannot store 'NaN' values." and the columns are `NOT NULL`.
The change description states the limit, while the docstring a caller reads does not.
The refusal itself is right: nothing wrong is stored. It was read from the assembly's strings, not run.

## Focus answers

- **Round trip:** the doubles are bound and read as doubles in `REAL` columns, with no conversion.
  Infinity should round-trip and NaN is refused; neither was run.
  Every `FlowRegime` member is stored by name and parsed by name, and the test saves all three.
- **Constructor and `Dispose`:** a failed table creation leaks the connection, see F1.
  `Dispose` closes the connection; the pooling question is under `Rejected`.
- **Tests:** the one test asserts all three required behaviours through the native library.
  It would fail if a value were lost or swapped, if a second save did not replace the first, or if an unknown name gave anything but `null`.
- **Comments, commit message, README and package reference:** they match the code, and the package version is the one asked for. The one gap is F2.

## Rejected

- `Dispose` leaves a pooled native handle open for a file database: this is the provider's default, the class comment speaks of the store's connection, which is closed, and a caller can set `Pooling=False` in the connection string it supplies.
- Missing tests for NaN, infinity and a failed table creation: none has broken before, and none stores wrong data or loses any, so the test-economy rule does not admit them.
- One test covering three behaviours: the testing rules prefer a few broad tests, and each behaviour has its own assertion.
