```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were applied as proposed (F1, F2).

no findings

- **F1:** the new `PipeFlowCalculator` summary matches the bounded, turbulent-only cache. A flow that was not stored, because the cache was full or the flow is laminar, is not "remembered", so the sentence promises nothing for it.
- **F2:** `TryGetValue` followed by `Set` with `Size = 1` keeps the key type and the per-entry size. A throwing inner model still stores nothing, and concurrent misses on one key can still call the inner model more than once, as before. I judged this from knowledge of `MemoryCache`, not by reading its source. The gate passed 150 of 150 tests after the change.

Tool calls: none.
