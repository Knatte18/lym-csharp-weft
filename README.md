# Board

Rendered 2026-12-25 18:34 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | _halts_ (default) · [table](AUTONOMY.md) | _batch_ (default) | _bug_ (default) | **off** | _off_ (machine) | **4** | _auto_ (default) | _auto_ (default) | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | _auto_ (default) |
| Intake | every `60` min, triage wait `24` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 5d 1h left, until Dec 30 19:48 UTC; `B [2]` 2d 15h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P0 Root: entries under no project](project-root.md) (4)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Add Quantity.ValueIn and use it in Pipe.From**<br>• A method that returns a quantity value in a given unit, used by the hydraulics project | [`quantity-value-in`](design-quantity-value-in.md) | darn | Darn-Write | neve | `A [1]` | 1m<br>1m |  |
| T3 | **Move the slow units test into its own test project**<br>• A new NUnit project holds the slow round-trip test | [`slow-units-test-project`](design-slow-units-test-project.md) | darn | Drift-Expect | neve | `A [1]` | 1m<br>1m |  |
| T4 | **Add the flow unit m3/h**<br>• Pipe flow is often quoted in cubic metres per hour | [`add-cubic-metre-per-hour`](design-add-cubic-metre-per-hour.md) | darn | starting · Worktree-Create | neve |  | 1m<br>1m |  |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Rename PipeFlowResult to PipeFlowSolution**<br>• Rename the public type across the projects of the solution | [`rename-pipe-flow-result`](design-rename-pipe-flow-result.md) | darn |  | 1 |  | 1m<br>1m |  |
