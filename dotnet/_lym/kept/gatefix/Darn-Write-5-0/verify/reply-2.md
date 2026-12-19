# Gate fixer reply

I fixed nothing and made no commit. The worktree is clean.

## Left: tier0 exit 1

The report shows no failing test.
The log shows `System.Net.Sockets.SocketException (13): Permission denied` when vstest binds its local socket (`TcpListener.Start`).
The test run aborted with 0 tests discovered, so no code in `Quantity.cs` or `QuantityTests.cs` was run.

I re-ran `lym gate test --gate darn-write` from this fixer session.
It failed even earlier, in the build.
The `dotnet` CLI could not create `/home/knatte/.dotnet` (`UnauthorizedAccessException`).
The gate also reported that it cannot start its farm listener inside a tent.

Both failures come from the sandbox the gate ran in: socket bind and home-directory writes are denied.
They do not come from the product code.
Changing code would not clear them, and the rules forbid changing behaviour to satisfy a check.

Way forward: run the gate where vstest can bind a local socket and `dotnet` can write its home directory, for example `lym gate farm start` from a host shell outside any tent.
The gate run after this reply will show whether the tests pass.
