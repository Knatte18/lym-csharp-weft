No fix made; the worktree is unchanged and clean.

## Left

- **tier0 exit 1 with 0 tests discovered.**
  The log shows `System.Net.Sockets.SocketException (13): Permission denied` while vstest binds its test-host socket.
  No test failed or ran, and no source line is implicated, so this is the sandbox denying the bind, not a code fault.
  Fixing it would mean changing the environment, which is outside this fixer's scope.
- **Re-run of `lym gate test --gate darn-write` in this session.**
  The build step failed before tier0 with `Access to the path '/home/knatte/.dotnet' is denied`.
  The session runs in a nested tent that cannot write the home directory, and the gate cannot start its farm listener from inside a tent.
  The code was not compiled or tested here.
  A run from a host shell outside any tent, after `lym gate farm start`, can judge the change to `Quantity.cs` and `QuantityTests.cs`.
