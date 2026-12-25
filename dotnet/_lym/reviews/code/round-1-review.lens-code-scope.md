```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the decision record (lens code-scope).

**Decisions** (the record holds only `## Goal`, with no `Added after Discussion` entries)
- G1: rename the public record `PipeFlowResult` to `PipeFlowSolution` everywhere in the solution.
- G2: no behaviour changes.
- G3: no alias stays.

**Per change**
- C1, the record declaration renamed (`PipeFlow.cs:6`): traces to G1.
- C2, the uses of the name updated: forced by C1 and asked for by G1's "everywhere".
  - `PipeFlow.cs:43` and `PipeFlow.cs:51`
  - `ResultFormatter.cs:18`
  - `ResultFormatterTests.cs:31`
- C3, a space added after a comma in a `[TestCase]` attribute (`ResultFormatterTests.cs:23`, commit 75821fe): traces to none. The rename does not force it, and no `Pattern-Departure:` trailer explains it.

**Per decision**
- G1: built by C1 and C2. The inherited search of tracked files finds no `PipeFlowResult` left.
- G2: held by every hunk. C1 and C2 change only the type name, and C3 changes only whitespace, so the test case's arguments stay the same.
- G3: held. The search finds no `using` alias, `TypeForwardedTo` or `Obsolete` type.

**Finding 1**
- Severity: NIT
- Class: scope
- Location: `dotnet/tests/LymCsharp.Hydraulics.Tests/ResultFormatterTests.cs:23`
- Summary: Commit 75821fe changes `0.0,FlowRegime.Laminar` to `0.0, FlowRegime.Laminar` on a line the rename does not touch, so the change traces to no goal point.
- Evidence: diff piece 003, lines 9-10, where the removed line shows the missing space was there at the merge base. Decision record line 4 asks only for the rename.
- Mitigating: the file is one the rename changes, and `scribe:code-quality` says to "format the files you changed, no others", which covers formatting this file. The edit has no effect on behaviour, so the handler may reasonably reject this finding.

Tool calls: none. Throwaway repositories created: none.
