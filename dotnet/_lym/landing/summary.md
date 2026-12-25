# Bound the friction factor cache at 4096 entries

`CachedFrictionModel` kept every factor it computed, so a long sweep over many flows grew without bound.
It now holds at most 4096 factors, in a `MemoryCache`.
After more distinct flows than that, a repeated turbulent flow may reach the inner model again.
The summaries of `CachedFrictionModel` and `PipeFlowCalculator` say so.

Laminar calls still go straight to the inner model, and a Reynolds number that is not positive still throws.

## Design decisions

- `LymCsharp.Hydraulics` gains a dependency on the NuGet package `Microsoft.Extensions.Caching.Memory` 10.0.16.
- Each entry has size 1 against a size limit of 4096, and the choice of which entries to keep is left to `MemoryCache`.
  The new test asks for more flows than the limit and checks only the returned factors, not what was evicted or when.
- `FrictionFactor` uses `TryGetValue` and `Set` rather than a factory lambda,
  which would capture the method's parameters and allocate a closure on every call.

## To check by hand

- The `PipeFlowCalculator` summary in `dotnet/src/LymCsharp.Hydraulics/PipeFlow.cs` promised to remember every solved flow,
  which the limit makes false.
  Confirm that its new wording matches what the cache does.

## Merge danger

**Door:** two-way
**Blast radius:** hydraulics
