# Board

Rendered 2026-12-25 19:59 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | _halts_ (default) · [table](AUTONOMY.md) | _batch_ (default) | _bug_ (default) | **off** | _off_ (machine) | **4** | _auto_ (default) | _auto_ (default) | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm** |
| Intake | every `60` min, triage wait `24` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 4d 23h left, until Dec 30 19:48 UTC; `B [2]` 2d 13h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P0 Root: entries under no project](project-root.md) (4)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Bound the friction factor cache**<br>• CachedFrictionModel keeps at most 4096 factors, in a MemoryCache | [`bounded-friction-cache`](design-bounded-friction-cache.md) | darn | Darn-Write | neve | `A [1]` | 1m<br>1m |  |
| T2 | **Store pipe flow results in SQLite**<br>• PipeFlowSolutionStore saves and finds results by name | [`sqlite-solution-store`](design-sqlite-solution-store.md) | darn | Drift-Expect | neve | `A [1]` | 1m<br>1m |  |
| T5 | **Manage package versions centrally, with lock files**<br>• Directory.Packages.props, packages.lock.json and NUnit 4.6.1 | [`central-package-versions`](design-central-package-versions.md) | darn | starting · Worktree-Create | neve |  | 1m<br>1m |  |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Map a Quantity to a flat record**<br>• A mapper generated at build time turns a Quantity into its value and symbol | [`quantity-record-mapper`](design-quantity-record-mapper.md) | darn |  | 1 |  | 1m<br>1m |  |
