No code fixed; no commit made.

The one failure, `tier0 (exit 1)`, is an environment fault, not a test or source failure.
In the report, vstest could not bind its socket (`SocketException (13): Permission denied`) and discovered 0 tests.

My re-run of `lym gate test --gate darn-write` failed earlier, in the build.
`dotnet` could not create `/home/knatte/.dotnet` (`Access to the path '/home/knatte/.dotnet' is denied`).
The gate also said it cannot start the farm listener inside a tent, and that `lym gate farm start` must run from a host shell outside any tent.

Left for the operator: run the gate from a host shell, or give the tent a writable dotnet home and socket permission.
The worktree is clean.
