```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the decision record, lens code-scope.

**Decisions** (the record's `## Goal`, matching the board entry; there are no `Added after Discussion` entries)

- G1: reference `Riok.Mapperly` 4.3.1 in `LymCsharp.Units.csproj` as a build-time package that does not flow to referencing projects.
- G2: add the record `QuantityRecord` to `LymCsharp.Units`, with the value and the unit's symbol.
- G3: add the static partial class `QuantityMapper`, marked `[Mapper]`, with a partial method from `Quantity` to `QuantityRecord` and no hand-written body.
- G4: add a test in `tests/LymCsharp.Units.Tests` that maps quantities of different units through the generated method and checks value and symbol.

**Per change**

| Change | Traces to |
|---|---|
| `LymCsharp.Units.csproj:3`, `PackageReference` 4.3.1 with `PrivateAssets="all"` | G1 |
| Same line, `ExcludeAssets="runtime"` | G1: it is part of "build-time package", keeping the runtime assembly out of the output |
| `QuantityRecord.cs:6`, `QuantityRecord(double Value, string UnitSymbol)` | G2 |
| `QuantityMapper.cs:8-13`, static partial class with `[Mapper]` and partial `ToRecord` | G3 |
| `QuantityMapper.cs:8`, `RequiredMappingStrategy.Target` | G3: it configures the requested attribute. The default, `Both`, warns on unmapped source members such as `IsZero` and `IsNegative` |
| `QuantityMapper.cs:12`, `this` on the parameter | G3: a form of the requested method; the goal fixes neither its name nor its form |
| `QuantityMapperTests.cs:7-27`, one table test over bar, mm and l/min | G4 |
| File header comments and XML summaries | Forced by G2 to G4 through the repository's comment rules |

**Per decision**

- G1: built by the csproj change. `project.assets.json` shows `suppressParent: All` and version 4.3.1.
- G2: built by `QuantityRecord.cs`.
- G3: built by `QuantityMapper.cs`. The body comes from the generator: the emitted source is `new QuantityRecord(quantity.Value, quantity.Unit.Symbol)`.
- G4: built by `QuantityMapperTests.cs`. It covers three units in three dimensions and asserts both members.

No change lacks a decision, and no decision lacks a change. The README describes `LymCsharp.Units` only at library level, so no traced change makes it stale.

**Findings:** none.

**Tool calls:** none made. **Throwaway repositories:** none created.
