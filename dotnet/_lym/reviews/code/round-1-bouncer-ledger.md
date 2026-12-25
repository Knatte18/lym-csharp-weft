---
round: 1
ledger:
  - key: readme-lockfile-project-reference
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding (F1).
README.md:14 asks for a restore and a lock file commit only after a package change, although a `ProjectReference` change also changes the lock files.
The review gives the replacement sentence.
