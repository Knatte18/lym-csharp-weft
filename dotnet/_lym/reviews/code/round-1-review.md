---
verdict: APPROVED
---

The diff makes the change the Goal asks for, and neither the four lenses nor the handler found a defect.

## Focus verdicts

- **Factor, symbol, dimension and lookup: no defect.**
  `CubicMetrePerHour` is `m3/h`, `Dimension.Flow`, with factor `1.0 / 3600.0` to the base cubic metre per second (`src/LymCsharp.Units/UnitCatalog.cs:17`).
  It is in `UnitCatalog.All` (`src/LymCsharp.Units/UnitCatalog.cs:25`), the only source `UnitRegistry.TryFind`, `Find` and `For` read.
  No other symbol equals `m3/h` when case is ignored.
- **`FlowToLitrePerSecond`: no defect.**
  The `l/min` row keeps the old input, expected value and 1e-9 tolerance, so no check is loosened.
  It now resolves `l/min` by symbol, and `ParseCases` still compares that lookup with `UnitCatalog.LitrePerMinute`.
  The `m3/h` row expects 10 l/s from 36 m3/h, a literal worked out apart from the code.
  It fails on a wrong factor and on a missing registry entry.
- **Lists outside the changed files: none found.**
  A search of `src`, `tests` and `README.md` shows no other list or count of the flow units.
  The README names the dimensions only, and the catalog's summary names the base units, which are unchanged.

## Evidence

`lym gate test tests/LymCsharp.Units.Tests` ran on this tree: the build had no warnings, and all 39 discovered tests passed.
That was a tier0 run; the slow round-trip test over every unit was not separately confirmed to be among them.
