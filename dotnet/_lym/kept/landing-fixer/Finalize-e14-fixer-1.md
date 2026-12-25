verdict: fixed

## Parent changes

## Fixes

- `e7ce6df` fixes the NU1008 restore errors that stopped the build: the versions of `Microsoft.Data.Sqlite`, `Microsoft.Extensions.Caching.Memory` and `Riok.Mapperly` moved unchanged from their project files into `Directory.Packages.props`, and the lock files were written again. `lym gate test --gate finalize` passed on this content before the commit: tier0 154 of 154, tier1 3 of 3. No test changed.
