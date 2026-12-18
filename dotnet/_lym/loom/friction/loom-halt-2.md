loom halted blocked at Drift-Await

```
drift: the baseline capture ended failed (drift: the drift capture command cannot start: shuttle: the tenter policy lets a start write /home/knatte/.local/state/lym/git-shim, which only the host writes for a session inside tenter, so lym runs no code of the worktree under it; the approved policy is older than the shipped agent policy, which grants no such write; way forward: from a host shell, copy internal/tenting/agentpolicy/grants.yaml of the loomyard repository, at the commit the running lym was built from, to the hub's _tenter/grants.yaml, /home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter/grants.yaml, then approve it with `TENTER_CONFIG_DIR=/home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter lym tenter approve`); way forward: lym drift capture followed by lym loom resume, which captures again on the branch point and re-enters this row, or lym drift defer followed by lym loom resume, which goes on with regression deferred
```

producer: Drift-Await
state: blocked
anomaly: escalation-to-human
history_entries: 4
trace_file: /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-isnegative/dotnet/.lym/logs/trace-20261218T195610Z-fe27cedd4092dc53-2749824.log

history:
- Preflight / done / 2026-12-18T19:53:16Z
- Record-Write / done / 2026-12-18T19:53:18Z
- Drift-Baseline / done / 2026-12-18T19:53:20Z
- Drift-Await / stuck / 2026-12-18T19:53:20Z / repeats 1, last at 2026-12-18T19:56:12Z
