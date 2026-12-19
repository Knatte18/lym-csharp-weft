# Add Quantity.IsNegative

`cs-quantity-is-negative` · Task · enhancement · running · Code-Burler-Review

Add `Quantity.IsNegative` to `dotnet/src/LymCsharp.Units/Quantity.cs`: true when the value is below zero, false for zero and negative zero, whatever the unit. Add one test with cases to `QuantityTests.cs`.