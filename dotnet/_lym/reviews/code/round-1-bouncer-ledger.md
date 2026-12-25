---
round: 1
ledger:
  - key: pipeflow-summary-unbounded-memory
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: friction-cache-lambda-closure-allocation
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round. The review approved the diff with two findings.

- `pipeflow-summary-unbounded-memory` (F1): the `PipeFlowCalculator` class summary still says every solved flow's factor is remembered. The review gives the replacement sentence.
- `friction-cache-lambda-closure-allocation` (F2): the `GetOrCreate` lambda captures the method parameters. The review gives the lookup-and-store replacement. The allocation cost was not measured.

No gating finding in this round.
