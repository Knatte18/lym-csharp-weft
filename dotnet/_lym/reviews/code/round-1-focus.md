---
round: 1
focus:
  - "dotnet/src/LymCsharp.Regression/OutputScrubber.cs, NumberPattern: with the new lookahead and regex backtracking over the optional fraction and exponent, can any part of a token glued to a letter or a dot (dotted versions, ellipses, trailing exponent forms, underscores) now be matched and rewritten?"
  - "dotnet/src/LymCsharp.Regression/OutputScrubber.cs, NumberPattern: does every free-standing number that ends a sentence now get rounded, including integer, negative and exponent forms, and a full stop followed by a space, quote or closing bracket?"
  - "dotnet/tests/LymCsharp.Regression.Tests/OutputScrubberTests.cs: does the added case fail without the fix, and do the existing cases still check that glued numbers stay untouched?"
  - "Comments in OutputScrubber.cs and the commit message with its Root-Cause line: do they describe what the pattern actually does and why the bug occurred?"
---
