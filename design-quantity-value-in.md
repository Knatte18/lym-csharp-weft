# Add Quantity.ValueIn and use it in Pipe.From

`quantity-value-in` · Task · enhancement · running · Code-Burler-Review

Add `double Quantity.ValueIn(IUnit target)` to `LymCsharp.Units`: the value of the quantity in `target`, with the same dimension check as `ConvertTo`.

Use it in `Pipe.From` in `LymCsharp.Hydraulics`, which today reads `ConvertTo(...).Value` three times.