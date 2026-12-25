---
round: 1
ledger:
  - key: store-ctor-connection-leak-on-failed-table-creation
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: save-docstring-omits-nan-precondition
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
It raised two non-gating findings, both on `PipeFlowSolutionStore.cs`: F1, the constructor does not dispose its connection when table creation fails, and F2, the `Save` docstring does not say that no number may be NaN.
Each finding text fixes the result of its correction, so both are mechanical.
