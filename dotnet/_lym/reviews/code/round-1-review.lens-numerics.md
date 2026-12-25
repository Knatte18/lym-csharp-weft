```yaml
lens: numerics
outcome: reported
```

Task: numerics lens over the `CachedFrictionModel` diff.

**Cases checked**
- **Key equality:** correct. The key is still the `(double, double)` tuple, now boxed. `ValueTuple.Equals(object)` compares the same exact doubles as the dictionary did, so close but distinct flows stay distinct.
- **NaN Reynolds:** unchanged by the diff. It passes both comparisons and is cached under a key that equals itself, as before. I ask for no guard, under the repository's rules.
- **Zero, negative and infinite Reynolds:** unchanged. The `<= 0` throw and the `< 2300` branch are untouched, and infinity reaches the cached path as before.
- **`0.0` against `-0.0` roughness:** unchanged. The two compare equal, as in the dictionary key.
- **Stored value:** correct. The `double` is boxed and unboxed with no conversion, so no precision is lost.
- **Size arithmetic:** correct. The size is 1 per entry against a limit of 4096, so there is no overflow or rounding.
- **Units:** correct. Both inputs are dimensionless and `PipeFlowCalculator` passes them unchanged.
- **Test inputs:** correct. `10_000.0 + step` is exact for every step. Adjacent factors differ by about 4e-9 or more, far above double spacing, so a factor returned for the wrong flow fails the exact comparison.
- **Test expectation:** correct. The exact `Is.EqualTo` is sound because both sides run the same deterministic fake formula.

**Findings**

1. Severity NIT, class `design`, location `dotnet/src/LymCsharp.Hydraulics/CachedFrictionModel.cs:37`
   - **Summary:** the factory lambda captures the method's parameters, so the compiler allocates a closure object at method entry on every call, including cache hits and the laminar calls that skip the cache.
   - **Evidence:** `CachedFrictionModel.cs:37-43` captures `reynolds` and `relativeRoughness`. The replaced lambda read them from its `key` argument. This rests on how the C# compiler places closures for captured parameters; I did not measure it.
   - **Possible fix:** call `TryGetValue` first, and on a miss compute the factor and store it with `Set` and a size of 1. That needs no lambda. Boxing the key remains, since `MemoryCache` takes an `object` key.

I found no numerical stability, precision, unit or physical-range defect.

Tool calls: none. Throwaway repositories created: none.
