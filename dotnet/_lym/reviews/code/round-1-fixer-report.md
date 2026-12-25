---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1, commit `8786fc4`: the `PipeFlowCalculator` summary in `dotnet/src/LymCsharp.Hydraulics/PipeFlow.cs` now says friction factors are remembered for a limited number of flows.
- F2, commit `6b6b42f`: `CachedFrictionModel.FrictionFactor` looks up with `TryGetValue` and stores with `Set`, so it creates no capturing lambda.

No test was added or changed, so no red check was run.
`lym gate test` passed before each commit, with 150 tests passed and none failed.

## Self-check

No fork reported a finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
