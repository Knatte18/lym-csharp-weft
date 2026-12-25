# Rename PipeFlowResult to PipeFlowSolution

Renames the public record `PipeFlowResult` to `PipeFlowSolution` across the solution, with no change in behaviour.
No alias stays under the old name, so code outside the solution that names `PipeFlowResult` no longer compiles.

The change also adds a missing space in one test case's argument list in `ResultFormatterTests.cs`.

## Merge danger

**Door:** two-way
**Blast radius:** Hydraulics
