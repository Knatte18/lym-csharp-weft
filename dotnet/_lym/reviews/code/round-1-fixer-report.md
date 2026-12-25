---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Both findings touch `src/LymCsharp.Reporting/PipeFlowSolutionStore.cs`, so they are one commit, `7245466`.

- F1: the constructor runs `connection.Open()` and `CreateTableWhenMissing()` in a `try` block whose `catch` disposes the connection and rethrows.
- F2: the summary of `Save` says that no number in the result may be NaN.

No test was added or changed, so there was nothing to red-check.
`lym gate test` passed: 150 passed, 0 failed, 0 skipped.

With connection pooling, the provider's default, disposing the connection may keep the native handle in the pool.
This is the same behaviour as the store's `Dispose`.

## Self-check

No fork reported a finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
