loom halted blocked at Finalize

```
the task worktree could not be put back on its branch from the chain commit 9212a55693fe785aeef7ab05cb32c79980454ca7: fabricengine: /home/knatte/Code/lym-csharp-LYMHUB/central-package-versions has uncommitted changes, so nothing is checked out: dotnet/src/LymCsharp.Hydraulics/packages.lock.json, dotnet/src/LymCsharp.Regression/packages.lock.json, dotnet/src/LymCsharp.Reporting/packages.lock.json, dotnet/tests/LymCsharp.Hydraulics.Tests/packages.lock.json, dotnet/tests/LymCsharp.Regression.Tests/packages.lock.json; dirty paths: "dotnet/src/LymCsharp.Hydraulics/packages.lock.json", "dotnet/src/LymCsharp.Regression/packages.lock.json", "dotnet/src/LymCsharp.Reporting/packages.lock.json", "dotnet/tests/LymCsharp.Hydraulics.Tests/packages.lock.json", "dotnet/tests/LymCsharp.Regression.Tests/packages.lock.json"; way forward: clean them in the task worktree, then `lym loom resume`
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/lym-csharp-LYMHUB/central-package-versions/dotnet/.lym/logs/trace-20261225T201225Z-fb2cf16bd3689fdc-908232.log

history:
- Preflight / done / 2026-12-25T19:59:57Z
- Record-Write / done / 2026-12-25T19:59:58Z
- Drift-Baseline / done / 2026-12-25T19:59:59Z
- Drift-Await / done / 2026-12-25T20:00:07Z
- Drift-Expect / done / 2026-12-25T20:00:25Z
- Darn-Write / done / 2026-12-25T20:02:13Z
- Drift-Verify / done / 2026-12-25T20:03:26Z
- Code-Bouncer / stuck / 2026-12-25T20:03:48Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-25T20:07:35Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-25T20:10:37Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-25T20:10:51Z
- Drift-Recheck / done / 2026-12-25T20:11:48Z
- Describe / done / 2026-12-25T20:12:25Z
- PR-Review / done / 2026-12-25T20:12:25Z
- Finalize / stuck / 2026-12-25T20:14:02Z
