loom halted blocked at Drift-Await

```
drift: the baseline capture ended failed (exit 1; it ran in /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet and its last output was: lym tenter: the read-only path worktree-claude names /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/.claude, which matches no existing path; it is skipped, and nothing keeps it read-only / The build failed. Fix the build errors and run again.), log /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet/_lym/drift/logs/capture-20261216T182947.934Z.log; way forward: lym drift capture followed by lym loom resume, which captures again on the branch point and re-enters this row, or lym drift defer followed by lym loom resume, which goes on with regression deferred
```

producer: Drift-Await
state: blocked
anomaly: escalation-to-human
history_entries: 8
trace_file: /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet/.lym/logs/trace-20261216T182948Z-add85bd1fb708e16-3623922.log

history:
- Preflight / stuck / 2026-12-16T18:10:39Z
- Preflight / done / 2026-12-16T18:12:07Z
- Record-Write / done / 2026-12-16T18:12:08Z
- Drift-Baseline / stuck / 2026-12-16T18:13:10Z
- Drift-Baseline / goto / 2026-12-16T18:14:06Z
- Drift-Baseline / stuck / 2026-12-16T18:15:06Z / repeats 1, last at 2026-12-16T18:18:32Z
- Drift-Baseline / done / 2026-12-16T18:29:47Z
- Drift-Await / stuck / 2026-12-16T18:34:49Z
