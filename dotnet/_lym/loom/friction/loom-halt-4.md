loom halted blocked at Drift-Baseline

```
drift capture halt: drift defer halt: the baseline capture did not start: drift: the capture child did not record its start within 30s on each of 2 starts, and each was ended; its log is /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet/_lym/drift/logs/capture-child-20261216T181732.593Z.log; way forward: lym loom resume to capture again, or lym drift defer followed by lym loom resume to go on with regression deferred
```

producer: Drift-Baseline
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet/.lym/logs/trace-20261216T181732Z-0fb6f7c46005bb23-3312068.log

history:
- Preflight / stuck / 2026-12-16T18:10:39Z
- Preflight / done / 2026-12-16T18:12:07Z
- Record-Write / done / 2026-12-16T18:12:08Z
- Drift-Baseline / stuck / 2026-12-16T18:13:10Z
- Drift-Baseline / goto / 2026-12-16T18:14:06Z
- Drift-Baseline / stuck / 2026-12-16T18:15:06Z / repeats 1, last at 2026-12-16T18:18:32Z
