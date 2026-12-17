The verify command failed with exit code 1.

Full log: /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/dotnet/.lym/verify/verify-1.log

Log tail:

gate test: diff scope from 93bbb451f1e2d9c91014ed1a3fa216e42559af60 for tier0
lym tenter: the read-only path worktree-claude names /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/.claude, which matches no existing path; it is skipped, and nothing keeps it read-only

Build FAILED.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:10:00.35
gate test: build before tier0 wall 600.7s exit 1 log /home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs/20261216T203024Z-build-731411.log
gate test: tier0 did not run, since the build failed; see /home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs/20261216T203024Z-build-731411.log
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 93bbb451f1e2d9c91014ed1a3fa216e42559af60`
gate test: failure report, every failure of this call:
build (exit 1), log /home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs/20261216T203024Z-build-731411.log:
  its output:
    lym tenter: the read-only path worktree-claude names /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-iszero/.claude, which matches no existing path; it is skipped, and nothing keeps it read-only
    Build FAILED.
    0 Warning(s)
    0 Error(s)
    Time Elapsed 00:10:00.35
gate test: the change touches dotnet/src/LymCsharp.Units/Quantity.cs, dotnet/tests/LymCsharp.Units.Tests/QuantityTests.cs
gate test: failed runs: build (exit 1), tier0 (blocked by the build); the exit code is build's
