## Goal

```markdown
`CachedFrictionModel` keeps every factor it has computed and never evicts one, so a long sweep over many flows grows without bound.

- Reference the NuGet package `Microsoft.Extensions.Caching.Memory`, version `10.0.16`, in `src/LymCsharp.Hydraulics/LymCsharp.Hydraulics.csproj`.
- Keep the factors in a `MemoryCache` of that package, with a size limit of 4096 entries and a size of 1 for each entry, in place of the `ConcurrentDictionary`.
- Keep everything else the class does: below a Reynolds number of 2300 every call goes to the inner model, a repeated turbulent call does not, and a Reynolds number that is not positive throws.
- Update the class's summary, which says the cache is never evicted.
- Extend `CachedFrictionModelTests` with a case that asks for more distinct flows than the limit and checks that every returned factor is the inner model's.
  Do not assert which entries were evicted, or when.

The package may be missing from this machine's package folder; `dotnet restore` fetches it from nuget.org.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
