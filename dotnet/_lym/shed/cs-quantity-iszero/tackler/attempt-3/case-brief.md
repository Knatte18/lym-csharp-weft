# Case brief: run cs-quantity-iszero, stop 20261216T181507.267534305Z-3 (Drift-Baseline, blocked, history 6)

## 1. The question the next judge must answer

Why does the drift capture child never record its start within 30s, on each of two starts, so that Drift-Baseline stays blocked, and which fix is right: repair the stall, or `lym drift defer` and go on with regression deferred?

## 2. The facts

- Stop reason, verbatim in substance: "drift capture halt: drift defer halt: the baseline capture did not start ... did not record its start within 30s on each of 2 starts, and each was ended; its log is .../_lym/drift/logs/capture-child-20261216T181406.848Z.log". Envelope: `_lym/shed/cs-quantity-iszero/drive-reports/drive-envelope-20261216-191507-ebe2.json`, field `reason` and `loop.detail`.
- Step trace `.lym/shed/cs-quantity-iszero/steps/27d05f56d31e7ab1.trace.log`:
  - line 10, 19:14:06.850: "drift: capture child spawned", pid=3239575, start=1.
  - line 12, 19:14:36.860: SIGTERM to the capture child's process group (pgid 3239575).
  - line 17, 19:14:36.867: WARN "the capture child missed its start window and was ended; starting a fresh child".
  - line 18, 19:14:36.867: "drift: capture child spawned", pid=3254397, start=2.
  - line 20, 19:15:06.910: SIGTERM to pgid 3254397; line 23 at 19:15:06.947 child exited "signal: terminated".
  - line 30, 19:15:07.239: "shed: step done" outcome=stuck, state=blocked, next=Drift-Baseline.
- Stderr `.lym/shed/cs-quantity-iszero/steps/27d05f56d31e7ab1.stderr.log` line 1: the same WARN line.
- Child trace `.lym/logs/trace-20261216T181406Z-27d05f56d31e7ab1-3239575.log`, lines 1-2: the argv line, then one line at 19:14:06.930 spawning a "tenter run" start check. No line after it. The child never logs a start.
- Child trace `.lym/logs/trace-20261216T181437Z-27d05f56d31e7ab1-3254397.log`, lines 1-2: same pattern, the tenter check spawned at 19:14:37.194, nothing after.
- Capture child log `_lym/drift/logs/capture-child-20261216T181406.848Z.log`: 0 bytes. The earlier start, `capture-child-20261216T181209.660Z.log`, is also 0 bytes.
- Earlier, failing attempt on the same mechanism: trace `.lym/logs/trace-20261216T181209Z-2dcbe4e54c76fefb-3191934.log` (the same drift capture-child argv), 6481 bytes, same shape. Trace id 2dcbe4e54c76fefb, starts at 19:12:09 and 19:12:40.
- Prior tackler rulings on this run, which bound this decision:
  - `tackler/attempt-1/verdict.yaml`: hand-back at Preflight, unrelated (`{skip_file}` in drift.capture config).
  - `tackler/attempt-2/verdict.yaml`: resume with goto Drift-Baseline. `_lym/shed/cs-quantity-iszero/go-settle.jsonl` line 4, 19:14:06.058: restep to Drift-Baseline. This was the resume.
  - The stop returned to Drift-Baseline with the same reason (this stop, history 6 instead of 4). `go-stop.json` shows stop id ...-3, open.
- Driver log `.lym/loom/driver.log`: one line, `{"drove":true,"ok":true}`. It has no drift detail.

## 3. What I ruled out, and how

- A second resume: barred. Attempt-2 already resumed this same Drift-Baseline stop, and it came back unchanged (fact in section 2). The rules say hand-back or escalate.
- A config or argument fault in drift.capture: the stop's reason names a start-window timeout, not a config check. Attempt-1's `{skip_file}` problem was at Preflight, and this stop is at Drift-Baseline.
- A lym-level kill or leak: `runproc` reports "ended ... survivors=0" both times, and the children were stopped by the loop, not crashed. The child exit reason is only "signal: terminated", which is the timeout's own SIGTERM.
- A missing record of the start: the child logs its tenter spawn, so the child is alive and reaches the start check. What stalls, or what the start record waits on, is not visible in these logs.
- Not run: the tenter start check itself. Its probe walks `find` over many trees (`/home/knatte/go/bin`, `lym-csharp/.git/objects`, `/tmp/tmux-1000`, and others) and I did not time it. Running `find` across those trees is not a read of a named file, so I did not run it here.

## 4. Hypothesis (unverified)

Hypothesis: the drift capture child blocks inside its `tenter run` start check. The check's probe walks large trees with `find`, and on this machine that walk takes longer than the 30s start window, so the child is killed before it writes its start record. Both failed starts fit this: each child logs the tenter spawn and then nothing. The capture-child log is empty, so this reading is not proven. The next judge should time the tenter start check, or check whether the child's start record waits on it, before choosing between a fix and `lym drift defer`.
