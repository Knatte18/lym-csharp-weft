# Bound the friction factor cache at 4096 entries

`CachedFrictionModel` kept every factor it computed, so a long sweep over many flows grew without bound.
It now keeps them in a `MemoryCache` with a size limit of 4096, where each factor counts as 1.

Unchanged: a Reynolds number below 2300 always goes to the inner model,
and one that is not positive throws `ArgumentOutOfRangeException`.
A repeated turbulent flow is still answered from the cache while its factor is held.

## Design decisions

- `LymCsharp.Hydraulics` takes its first package reference, `Microsoft.Extensions.Caching.Memory` 10.0.16.
  A machine without the package needs access to nuget.org at the next restore.
- When the cache is full, `MemoryCache` does not store the new factor, and it evicts older entries in the background.
  After more than 4096 distinct flows, a repeated flow may therefore reach the inner model again.
  The returned factor is the inner model's either way, and the class summary states the limit.
- `CachedFrictionModel` does not become `IDisposable`: the cache holds only managed memory, and callers stay as they are.
- The class summary now states that the Reynolds number must be above zero, in place of naming the exception.

## Tests

`MoreDistinctFlowsThanTheCacheHoldsStillGetTheInnerModelsFactor` is a new test in `CachedFrictionModelTests`.
It asks for 5000 distinct flows twice and checks every factor against the inner model's.
No earlier test filled the cache past a few entries.
It asserts nothing about which entries are evicted, or when.

## Merge danger

**Door:** two-way
**Blast radius:** hydraulics
