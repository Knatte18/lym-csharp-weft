# Rename PipeFlowResult to PipeFlowSolution

The public record that `PipeFlowCalculator.Calculate` returns and `ResultFormatter.Format` takes is now named `PipeFlowSolution`.
Its members, their order and every computed or printed value are unchanged.

The old name is gone, with no alias or obsolete type left behind.
Code outside this solution that names `PipeFlowResult` must switch to the new name and be recompiled.

`ResultFormatter` and `ResultFormatterTests` keep their names, since they do not carry the record's name.

## Merge danger

**Door:** two-way
**Blast radius:** hydraulics
