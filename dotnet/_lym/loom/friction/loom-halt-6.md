loom halted blocked at Darn-Write

```
gate did not pass after 3 attempts; findings: /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet/.lym/shed/cs-quantity-iszero/gate-findings/Darn-Write.md; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 11
trace_file: /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet/.lym/logs/trace-20261216T183501Z-7c815a09079b5a73-3682937.log

history:
- Preflight / stuck / 2026-12-16T18:10:39Z
- Preflight / done / 2026-12-16T18:12:07Z
- Record-Write / done / 2026-12-16T18:12:08Z
- Drift-Baseline / stuck / 2026-12-16T18:13:10Z
- Drift-Baseline / goto / 2026-12-16T18:14:06Z
- Drift-Baseline / stuck / 2026-12-16T18:15:06Z / repeats 1, last at 2026-12-16T18:18:32Z
- Drift-Baseline / done / 2026-12-16T18:29:47Z
- Drift-Await / stuck / 2026-12-16T18:34:49Z
- Drift-Await / done / 2026-12-16T18:35:00Z
- Drift-Expect / done / 2026-12-16T18:35:00Z
- Darn-Write / stuck / 2026-12-16T20:18:41Z
