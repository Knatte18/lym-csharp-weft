loom halted blocked at Drift-Await

```
drift: the baseline capture ended failed (drift: the drift capture command cannot start: shuttle: tenter refused the start: lym tenter: config /home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter is not approved; run tenter approve from a terminal outside tenter, so lym runs no code of the worktree under it; way forward: for a config not approved or a layer missing since its approval, review and approve it with `TENTER_CONFIG_DIR=/home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter lym tenter approve` from your own terminal, outside tenter; for any other refusal, fix what tenter names); way forward: lym drift capture followed by lym loom resume, which captures again on the branch point and re-enters this row, or lym drift defer followed by lym loom resume, which goes on with regression deferred
```

producer: Drift-Await
state: blocked
anomaly: escalation-to-human
history_entries: 4
trace_file: /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-isnegative/dotnet/.lym/logs/trace-20261218T195320Z-7e32e0f63781b8b5-2703142.log

history:
- Preflight / done / 2026-12-18T19:53:16Z
- Record-Write / done / 2026-12-18T19:53:18Z
- Drift-Baseline / done / 2026-12-18T19:53:20Z
- Drift-Await / stuck / 2026-12-18T19:53:20Z
