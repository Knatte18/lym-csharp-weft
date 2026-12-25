```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `dd081075..HEAD` (`CachedFrictionModel`, its csproj and its test).

I read no 10.0.16 source, so statements about `MemoryCache` internals below come from knowledge of the library. I ran no test.

**Functions and branches**

| Function or branch | Case run | Result |
|---|---|---|
| `FrictionFactor`, guard | Re = 0 and Re = -5: throws `ArgumentOutOfRangeException` before the cache or inner model is touched. The guard is unchanged. | correct |
| `FrictionFactor`, laminar branch | Re = 2299.9: goes to the inner model and stores nothing. | correct |
| `FrictionFactor`, laminar boundary | Re = 2300: not below the limit, so it takes the cached path as before. | correct |
| Cache miss | (10000, 0.001) on an empty cache: the factory sets `Size` to 1, calls the inner model once with the method's own arguments, and the value is stored and returned. | correct |
| Cache hit | The same pair again: the boxed tuple key compares by value, so the stored double is returned without running the factory. | correct |
| Roughness zero | (10000, 0.0): an ordinary key. -0.0 equals 0.0 as a key, as it did in the dictionary. | correct |
| Re = NaN | Passes both comparisons and reaches the cache. NaN keys compare equal under tuple equality, so the behaviour matches the old dictionary. | correct, unchanged |
| Lambda capture | The factory uses the method's `reynolds` and `relativeRoughness`, the same values as the key, and runs synchronously inside the call. No key and value mismatch is possible. | correct |
| Entry 4096 | The total size reaches 4096, which does not exceed the limit, so the entry is stored. | correct |
| Entry 4097 | The entry is refused and compaction is queued in the background. `GetOrCreate` still returns the factory's result, so the caller gets the inner model's factor. | correct |
| Missing `Size` | A size-limited cache throws on an entry without a size. The factory sets it first on its only path. | correct |
| Inner model throws, such as `ColebrookFriction` not converging | The exception leaves the factory and passes through unwrapped. The entry is disposed with no value set, so nothing is stored, and the next call tries again. | correct |
| Two threads miss the same key | Both may call the inner model, and each returns its own result. `GetOrAdd` also allowed two factory calls. The repository's friction models are deterministic, so the values are equal. | correct |
| `factors` initializer | `SizeLimit` = 4096, set per instance. No failure path. | correct |
| `MoreDistinctFlowsThanTheCacheHoldsStillGetTheInnerModelsFactor` | 5000 distinct flows twice, compared in order with factors that differ per flow. A factor returned for the wrong flow fails it, and eviction timing cannot. | correct |
| csproj `PackageReference` | Version 10.0.16 has a `net10.0` library folder, which matches the target framework. | correct |

**Findings:** none.

**Tool calls:** none.
