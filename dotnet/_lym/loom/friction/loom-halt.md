loom halted blocked at Preflight

```
drift config check failed: drift: the drift capture command holds {skip_file}, which drift no longer renders; way forward: the operator or the hub orch removes every use of it, such as an -e NAME={skip_file} argument, from drift.capture with lym config drift --set from the hub's prime worktree, since a hub-wide config write is refused from any other session, then lym loom resume
```

producer: Preflight
state: blocked
anomaly: escalation-to-human
history_entries: 1
trace_file: /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet/.lym/logs/trace-20261216T181039Z-9e6c5858546ffa45-3162013.log

history:
- Preflight / stuck / 2026-12-16T18:10:39Z
