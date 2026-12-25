```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff `dd081075..HEAD` to the goal points of the decision record.

**Decisions** (the record has no `Added after Discussion` entries and no rulings)
- G1, reference `Microsoft.Extensions.Caching.Memory` 10.0.16 in the Hydraulics csproj: built by C1.
- G2, a `MemoryCache` with size limit 4096 and size 1 per entry, replacing the `ConcurrentDictionary`: built by C2.
- G3, keep everything else: held by C2.
  - The `reynolds <= 0` throw and the `< 2300` pass-through are untouched context lines.
  - A repeated turbulent call is still answered by `GetOrCreate` while its entry is held. The size limit G2 asks for causes the exception once the cache is full.
- G4, update the class summary that says the cache is never evicted: built by C3.
- G5, a test case with more distinct flows than the limit that checks every factor and asserts nothing about eviction: built by C5.

**Changes**
- C1, the `PackageReference` in a new `ItemGroup` (`LymCsharp.Hydraulics.csproj:2-4`): traces to G1.
- C2, the `using` swap, `MaximumFactorCount`, the `MemoryCache` field, and `GetOrCreate` with `entry.Size = 1` (`CachedFrictionModel.cs:1,17-19,34-40`): traces to G2.
- C3, the summary's "never evicted" sentence replaced by the 4096 bound and its consequence (`CachedFrictionModel.cs:10-11`): traces to G4.
- C4, the summary's `Throws <see cref="ArgumentOutOfRangeException"/>` sentence replaced by "The Reynolds number must be above zero." (`CachedFrictionModel.cs:9`): no goal point names it, but a traced change forces it.
  - C2 and C3 change this class and its summary.
  - `scribe:code-quality` says to rewrite a docstring that breaks its rules when the code is changed, and to state what the caller must provide, "Never say how the function can fail".
  - The rubric makes scribe binding on changed comments. The throw itself is unchanged, so G3 holds.
- C5, `MoreDistinctFlowsThanTheCacheHoldsStillGetTheInnerModelsFactor` (`CachedFrictionModelTests.cs:44-55`): traces to G5.
  - It asks for 5000 distinct flows, twice, and compares every factor with `CountingFriction.Factor`.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built.

Outside my lens: the `PipeFlowCalculator` summary (`PipeFlow.cs:13-17`) still says each calculator remembers the factor of "every flow it has solved". That belongs to code-affected-set.

Tool calls: none. Throwaway repositories: none.
