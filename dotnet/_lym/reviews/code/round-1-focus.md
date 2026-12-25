---
round: 1
focus:
  - "src/LymCsharp.Units/LymCsharp.Units.csproj: does the Riok.Mapperly reference behave as a build-time package that does not flow to the projects referencing LymCsharp.Units, and is anything the built library or its consumers need at compile or run time lost by the PrivateAssets and ExcludeAssets settings?"
  - "src/LymCsharp.Units/QuantityMapper.cs: what body does the generator emit for ToRecord? Settle that UnitSymbol comes from Quantity.Unit.Symbol and Value is carried unconverted, that RequiredMappingStrategy.Target holds for the members of Quantity, and that the build raises no Mapperly diagnostic."
  - "src/LymCsharp.Units/QuantityMapper.cs and QuantityRecord.cs: do the extension-method form, the doc comments and the file header comments match what the code does, the decision record's Goal and the repository's own conventions?"
  - "tests/LymCsharp.Units.Tests/QuantityMapperTests.cs: would the cases fail if the mapping converted the value to the base unit or took the symbol from the wrong member, and are the cases economical and in line with the neighbouring tests' style?"
---

The diff is one commit adding 49 lines in four files. The decision record holds only a Goal, so the Goal is the whole answer key; there is no plan, so the per-card check has nothing to run against.
