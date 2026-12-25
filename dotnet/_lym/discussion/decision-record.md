## Goal

```markdown
A `Quantity` holds its unit as an object, which does not serialise. Add a flat record of it and a mapper generated at build time.

- Reference the NuGet package `Riok.Mapperly`, version `4.3.1`, in `src/LymCsharp.Units/LymCsharp.Units.csproj`, as a build-time package that does not flow to the projects that reference it.
- Add the record `QuantityRecord` to `LymCsharp.Units`, with the value and the unit's symbol.
- Add the static partial class `QuantityMapper`, marked with Mapperly's `[Mapper]`, with a partial method that maps a `Quantity` to a `QuantityRecord`.
  Mapperly's source generator writes the method's body; write no body by hand.
- Add a test in `tests/LymCsharp.Units.Tests` that maps quantities of different units through the generated method and checks the value and the symbol.

The package may be missing from this machine's package folder; `dotnet restore` fetches it from nuget.org.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
