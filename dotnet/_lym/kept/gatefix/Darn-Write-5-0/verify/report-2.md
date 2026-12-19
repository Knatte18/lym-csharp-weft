The verify command failed with exit code 1.

Full log: /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-isnegative/dotnet/.lym/verify/verify-3.log

Failure lines:

gate test: failed runs: tier0 (exit 1); the exit code is tier0's

Log tail:

/home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-isnegative/dotnet/tests/LymCsharp.Regression.Tests/LymCsharp.Regression.Tests.csproj : warning NU1900: Error occurred while getting package vulnerability data: The proxy tunnel request to proxy 'http://127.0.0.1:3128/' failed with status code '403'."
    6 Warning(s)
    0 Error(s)

Time Elapsed 00:00:03.29
gate test: build before tier0 wall 4.1s exit 0 log /home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs/20261218T211059Z-build-217446.log
lym tenter: the read-only path worktree-claude names /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-isnegative/.claude, which matches no existing path; it is skipped, and nothing keeps it read-only

Welcome to .NET 10.0!
---------------------
SDK Version: 10.0.116

----------------
Installed an ASP.NET Core HTTPS development certificate.
To trust the certificate, run 'dotnet dev-certs https --trust'
Learn about HTTPS: https://aka.ms/dotnet-https

----------------
Write your first app: https://aka.ms/dotnet-hello-world
Find out what's new: https://aka.ms/dotnet-whats-new
Explore documentation: https://aka.ms/dotnet-docs
Report issues and find source on GitHub: https://github.com/dotnet/core
Use 'dotnet --help' to see available commands or visit: https://aka.ms/dotnet-cli
--------------------------------------------------------------------------------------
Test run for /home/knatte/Code/lym-csharp-LYMHUB/cs-quantity-isnegative/dotnet/tests/LymCsharp.Hydraulics.Tests/bin/Debug/net10.0/LymCsharp.Hydraulics.Tests.dll (.NETCoreApp,Version=v10.0)
VSTest version 18.0.2 (x64)

Starting test execution, please wait...
A total of 1 test files matched the specified pattern.
System.Net.Sockets.SocketException (13): Permission denied
   at System.Net.Sockets.Socket.UpdateStatusAfterSocketErrorAndThrowException(SocketError error, Boolean disconnectOnFailure, String callerName)
   at System.Net.Sockets.Socket.DoBind(EndPoint endPointSnapshot, SocketAddress socketAddress)
   at System.Net.Sockets.Socket.Bind(EndPoint localEP)
   at System.Net.Sockets.TcpListener.Start(Int32 backlog)
   at Microsoft.VisualStudio.TestPlatform.CommunicationUtilities.SocketServer.Start(String endPoint) in /_/src/vstest/src/Microsoft.TestPlatform.CommunicationUtilities/SocketServer.cs:line 83
   at Microsoft.VisualStudio.TestPlatform.CommunicationUtilities.TestRequestSender.InitializeCommunication() in /_/src/vstest/src/Microsoft.TestPlatform.CommunicationUtilities/TestRequestSender.cs:line 175
   at Microsoft.VisualStudio.TestPlatform.CrossPlatEngine.Client.ProxyOperationManager.SetupChannel(IEnumerable`1 sources, String runSettings) in /_/src/vstest/src/Microsoft.TestPlatform.CrossPlatEngine/Client/ProxyOperationManager.cs:line 207
   at Microsoft.VisualStudio.TestPlatform.CrossPlatEngine.Client.ProxyExecutionManager.InitializeTestRun(TestRunCriteria testRunCriteria, IInternalTestRunEventsHandler eventHandler) in /_/src/vstest/src/Microsoft.TestPlatform.CrossPlatEngine/Client/ProxyExecutionManager.cs:line 184

Test Run Aborted.
VSTEST_ARTIFACTS_DIRECTORY environment variable was not found, falling back to a user-private temporary directory. This is most likely caused by an outdated Microsoft.NET.Test.Sdk package reference in the test project.
gate test: tier0 computed host local wait 0.0s discovered 0 passed 0 failed 0 skipped 0 wall 1.1s exit 1 log /home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs/20261218T211100Z-tier0-217446.log
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 39f910ce2e0a482eb54c0bd6423b9d267b24e309`
gate test: failure report, every failure of this call:
tier0 (exit 1), log /home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs/20261218T211100Z-tier0-217446.log:
  no failing test or error line was read from its output; its log holds the cause
gate test: the change touches dotnet/src/LymCsharp.Units/Quantity.cs, dotnet/tests/LymCsharp.Units.Tests/QuantityTests.cs
gate test: failed runs: tier0 (exit 1); the exit code is tier0's
