```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set, covering what the diff's changes force outside the lines it touches.

Per change, the set found, covered or not:
- `Quantity.IsNegative`, a new public property (`dotnet/src/LymCsharp.Units/Quantity.cs:39-40`):
  - **Callers:** none. The repo-wide grep found it only at its definition and in its test. Covered, since an additive property has no caller to update.
  - **Tests:** `IsNegativeHoldsOnlyForAValueBelowZero` (`dotnet/tests/LymCsharp.Units.Tests/QuantityTests.cs:83-91`). Covered.
  - **Docs:** the only tracked markdown file is the root `README.md`, and it does not mention `Quantity` or `IsZero`. No doc describes the member set, so none is left stale.
  - **Rule documents:** the repo has no `PATTERN.md`, no `pattern/` directory and no tracked `CLAUDE.md`, so the PATTERN checks don't apply. The directive declares no PATTERN changes.
  - **Stencils:** the diff touches none, so the "Stencil wording" check doesn't apply.
- `QuantityTests`, one new test method: it reads `UnitCatalog.Psi`, which existing tests already use (`QuantityTests.cs:21,61`). No fixture changed. Covered.
- **Commit messages and departures:** fb572d4 carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: the diff loosens no check, departs from nothing and fixes no bug. Its message matches the diff.

Findings: none.

No throwaway repository was created.

Tool calls:
1. grep of the root `README.md` for `Quantity`/`IsZero`, and `git ls-files` for `.md`, `CLAUDE` and `PATTERN` files. My context had only grepped `.cs`/`.md` under `dotnet/` and never checked for docs or rule files at the worktree root.
