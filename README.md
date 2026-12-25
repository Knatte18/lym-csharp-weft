# Board

Rendered 2026-12-25 18:25 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | _halts_ (default) · [table](AUTONOMY.md) | _batch_ (default) | _bug_ (default) | **off** | _off_ (machine) | _3_ (default) | _auto_ (default) | _auto_ (default) | `8` |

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

## [P0 Root: entries under no project](project-root.md) (1)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Scrubber leaves a number that ends a sentence unrounded**<br>• OutputScrubber skips a number followed by a sentence-ending full stop | [`scrub-sentence-end`](design-scrub-sentence-end.md) | darn | starting · Worktree-Create | neve |  | 0m<br>0m |  |
