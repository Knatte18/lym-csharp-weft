# P0 Root: entries under no project

Rendered 2026-12-25 19:58 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy _halts_ (default) · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _off_ (machine) · Max runs **4** · Account _auto_ (default) · Tasks' account _auto_ (default)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Bound the friction factor cache**<br>• CachedFrictionModel keeps at most 4096 factors, in a MemoryCache | [`bounded-friction-cache`](design-bounded-friction-cache.md) | darn |  |  |  | 0m<br>0m |  |
| T2 | `draft` **Store pipe flow results in SQLite**<br>• PipeFlowSolutionStore saves and finds results by name | [`sqlite-solution-store`](design-sqlite-solution-store.md) | darn |  |  |  | 0m<br>0m |  |
| T4 | `draft` **Map a Quantity to a flat record**<br>• A mapper generated at build time turns a Quantity into its value and symbol | [`quantity-record-mapper`](design-quantity-record-mapper.md) | darn |  |  |  | 0m<br>0m |  |
| T5 | `draft` **Manage package versions centrally, with lock files**<br>• Directory.Packages.props, packages.lock.json and NUnit 4.6.1 | [`central-package-versions`](design-central-package-versions.md) | darn |  |  |  | 0m<br>0m |  |
