---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `README.md:14` now asks for a restore and a commit of the changed `packages.lock.json` files after a change to a package or a project reference.
  The premise holds: `dotnet/src/LymCsharp.Reporting/packages.lock.json` holds only `Project` entries.
  Committed as `9efee5c`.
  `lym gate test` passed tier0 on the whole scope: 149 passed, 0 failed, 0 skipped.
  No test was added or changed, and no restore was run with a changed reference.

## Self-check

No fork reported a finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
