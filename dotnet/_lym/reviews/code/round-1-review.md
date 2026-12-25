---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: dotnet/src/LymCsharp.Hydraulics/PipeFlow.cs#PipeFlowCalculator
    summary: "The PipeFlowCalculator class summary still says each calculator remembers the factor of every flow it has solved, which the 4096 limit makes false."
    fix: "In the PipeFlowCalculator class summary, replace the sentence that starts \"Each calculator remembers the friction factor of every flow\" with: \"Each calculator remembers friction factors for a limited number of flows at a Reynolds number of 2300 or more, so a flow repeated while its factor is remembered skips the friction model and gets the same result.\" Break it over /// lines as the surrounding summary does. Leave the number 4096 out, so it stays stated in CachedFrictionModel alone. Change no code in the file."
  - id: F2
    severity: LOW
    class: design
    origin: lens:numerics
    location: dotnet/src/LymCsharp.Hydraulics/CachedFrictionModel.cs#FrictionFactor
    summary: "The factory lambda captures both method parameters, so every call allocates a closure object, cache hits and laminar calls included, and every turbulent call a delegate too."
    fix: "In FrictionFactor, replace the GetOrCreate call with a lookup and a store that need no lambda: `object key = (reynolds, relativeRoughness);`, then `if (factors.TryGetValue(key, out double cachedFactor)) { return cachedFactor; }`, then `var factor = inner.FrictionFactor(reynolds, relativeRoughness);`, `factors.Set(key, factor, new MemoryCacheEntryOptions { Size = 1 });` and `return factor;`. TryGetValue and Set are extension methods of CacheExtensions in the namespace the file already imports. Leave the guard and the laminar branch as they are, and add no test, since the existing CachedFrictionModelTests cover hit, miss and over-limit behaviour."
---

# Round 1 review

The diff makes every change the goal asks for: the package reference, the 4096-entry `MemoryCache` with size 1 per entry, the summary update and the over-limit test.
Two findings remain, neither blocking.

`lym gate test ./tests/LymCsharp.Hydraulics.Tests` answered with a carried pass of this tree, so no test ran again in this round.
Statements below about `MemoryCache` internals come from knowledge of the library and its shipped XML docs; its source was not read.

### [MEDIUM] PipeFlowCalculator's summary still promises an unbounded memory

**Location:** `dotnet/src/LymCsharp.Hydraulics/PipeFlow.cs#PipeFlowCalculator`

**Issue:** The summary says "Each calculator remembers the friction factor of every flow it has solved at a Reynolds number of 2300 or more, so a repeated flow skips the friction model and gets the same result."
The calculator owns a `CachedFrictionModel` (`PipeFlow.cs:20`), which now holds at most 4096 factors.
After more distinct flows than that, a repeated flow may reach the friction model again.
The diff made this public description false and did not touch it.

### [LOW] The cache lookup allocates a closure on every call

**Location:** `dotnet/src/LymCsharp.Hydraulics/CachedFrictionModel.cs#FrictionFactor`

**Issue:** The replaced lambda read its inputs from the `key` argument and captured only the instance.
The new one captures `reynolds` and `relativeRoughness`, which are method parameters, so the compiler creates the closure object at method entry.
That adds an allocation to hits, which the cache exists to make cheap, and to laminar calls, which skip the cache because they are cheap.
This rests on how the C# compiler places captured parameters; the cost was not measured.
Boxing the key stays either way, since `MemoryCache` takes an `object` key.

## Focus verdicts

- **Precondition sentence in the summary:** not a defect.
  See the first rejected item.
- **Summary claims against `MemoryCache` semantics:** they hold.
  A new entry that would pass the limit is not stored, its value is still returned, and compaction runs in the background.
  "Holds at most 4096 factors" and "may reach the inner model again" are both true.
  Concurrent misses on one key can call the inner model more than once, as `GetOrAdd` also allowed, and the summary does not promise otherwise.
- **Factory lambda:** F2.
- **Ownership of the disposable cache:** not a defect.
  See the second rejected item.
- **Package reference:** not a defect.
  The repository tracks no central version file, lock file or NuGet config, and its test projects declare versions inline in an `ItemGroup` of their own ahead of the project references, as this one does.
- **Over-limit test:** not a defect.
  It asks for 5000 distinct flows twice, so it passes the limit, and it asserts nothing that depends on eviction.
  Each flow has its own expected factor, so a factor returned for the wrong flow fails it.

## Rejected

- The summary no longer names `ArgumentOutOfRangeException`: scribe says to state what the caller must provide and never how a function can fail, and to rewrite a docstring that breaks this when its code changes. The throw is unchanged and `NonPositiveReynoldsThrowsWithoutReachingInnerModel` still pins it.
- `CachedFrictionModel` does not dispose its `MemoryCache`: the cache holds only managed memory here, so it is collected with its owner. Making the class disposable would spread to `PipeFlowCalculator` and its callers, which the goal does not ask for.
- The new test is a top-level function: the goal asks for this case, and no existing test in the class goes past a few entries.
- No `Root-Cause:` trailer: the board labels the task an enhancement, and it bounds a cache that was documented as never evicted.
