```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff's changes force outside the lines it touches (lens `code-affected-set`).

**Affected set, per change**

1. New public member `Quantity.IsZero` (`src/LymCsharp.Units/Quantity.cs:36-37`)
   - Callers: none besides the new test. The search for `IsZero` over `src`, `tests` and the README hits only the definition and `QuantityTests.cs:78,80`. Covered.
   - Existing constructors and users of `Quantity` (`ResultFormatter.cs:20`, `RegressionCases.cs`, `Pipe.cs:10`, `PipeFlow.cs:37,43,54`, the hydraulics tests): the positional signature is unchanged, so nothing is forced. Covered.
   - Record equality, asserted at `QuantityTests.cs` in `ParseReadsValueAndUnit` and `ParseReadsBackToStringOutput`: a computed property adds no backing field, so equality and hashing are unchanged. Covered.
   - Text output: a record struct's generated `ToString` would list a new public property, but `Quantity` overrides `ToString`. `ToStringShowsValueAndSymbol` and the regression baselines are therefore unaffected. Covered.
   - Serialization and reflection: no `JsonSerializer`, `GetProperties` or `PrintMembers` use in `src` or `tests`. Covered.
   - Existing zero comparisons that the property could replace: the search for `Value == 0` and `== 0.0` finds only the new line. Covered.
   - Docs: `README.md` describes `LymCsharp.Units` as "unit conversion for pressure, length and flow" and lists no members, so it stays correct. Covered.
2. New test `IsZeroHoldsOnlyForAZeroValue` (`tests/LymCsharp.Units.Tests/QuantityTests.cs:74-81`)
   - No fixture, shared case source or other test depends on it. Covered.
3. Rule documents
   - The search found no `PATTERN.md`, constraints document or tracked `CLAUDE.md`, and the directive declares no PATTERN changes. Nothing to land.
   - Stencil wording: the diff changes no stencil.
4. Commit messages
   - `ad0c68f`, "Add Quantity.IsZero, true when the value is zero", matches the diff. It carries no trailer and needs none, since it is no bug fix, loosened check or departure.

**Findings**

None.

**Tool calls**

None made; the inherited context held the full set.
