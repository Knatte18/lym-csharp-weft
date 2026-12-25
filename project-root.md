# P0 Root: entries under no project

Rendered 2026-12-25 18:34 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _halts_ (default) · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _off_ (machine) · Max runs **4** · Account _auto_ (default) · Tasks' account _auto_ (default)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Add Quantity.ValueIn and use it in Pipe.From**<br>• A method that returns a quantity value in a given unit, used by the hydraulics project | [`quantity-value-in`](design-quantity-value-in.md) | darn | Darn-Write | neve | `A [1]` | 1m<br>1m |  |
| T3 | **Move the slow units test into its own test project**<br>• A new NUnit project holds the slow round-trip test | [`slow-units-test-project`](design-slow-units-test-project.md) | darn | Drift-Expect | neve | `A [1]` | 1m<br>1m |  |
| T4 | **Add the flow unit m3/h**<br>• Pipe flow is often quoted in cubic metres per hour | [`add-cubic-metre-per-hour`](design-add-cubic-metre-per-hour.md) | darn | starting · Worktree-Create | neve |  | 1m<br>1m |  |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Rename PipeFlowResult to PipeFlowSolution**<br>• Rename the public type across the projects of the solution | [`rename-pipe-flow-result`](design-rename-pipe-flow-result.md) | darn |  | 1 |  | 1m<br>1m |  |
