```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. **Factors are bounded at 4096, so a repeated flow may reach the inner model again.**
   - `PipeFlowCalculator` in `PipeFlow.cs` is the only production owner of a `CachedFrictionModel`. Its code is covered, since it needs no change to get correct factors. Its class summary is **not covered** (finding 1).
   - `RegressionCases.cs:54` builds a new calculator for each case and calls it once, so the bound is never reached. Covered.
   - The `PipeFlowTests` repeated-flow test (`CallCount` is 1) uses one flow, far below the limit. Covered.
   - `PipeFlowTests.DropGrowsMonotonicallyAcrossFlowSweep` runs 100,000 distinct flows through one calculator, past the limit. It asserts only the pressure drop, which does not depend on what the cache holds. Covered by reading; I did not run it.
   - The existing `CachedFrictionModelTests` cases use at most three keys. Covered.
   - `README.md` does not mention the cache. Covered.
2. **The backing store is now `MemoryCache`, which is disposable.**
   - The field is private and the constructor and `FrictionFactor` signatures are unchanged, so no caller is forced to change. Covered.
3. **`LymCsharp.Hydraulics` has a new package reference.**
   - The Reporting, Regression and test projects get it through their project references. Covered.
   - The repository tracks no `Directory.Packages.props`, lock file or NuGet config that would need an entry. Covered.
   - The README build instructions stay correct. Covered.
4. **The class summary states a precondition in place of the exception.**
   - The thrown type, the parameter name and the message are unchanged, and `NonPositiveReynoldsThrowsWithoutReachingInnerModel` still matches. Covered.
5. **Rule documents and commit message.**
   - The tracked files hold no `PATTERN.md`, no `pattern/` directory and no stencil, and no declared changes are rendered.
   - The one commit message carries no trailer and claims no measurement or agreement. Its description matches the diff.

**Findings**

1. **MEDIUM, consistency**
   - **Location:** `dotnet/src/LymCsharp.Hydraulics/PipeFlow.cs#PipeFlowCalculator`
   - **Summary:** The class summary still promises that every solved flow is remembered, which the 4096 limit makes false.
   - **Evidence:** The `PipeFlowCalculator` summary in `PipeFlow.cs`, directly above the class declaration at line 18, reads "Each calculator remembers the friction factor of every flow it has solved at a Reynolds number of 2300 or more, so a repeated flow skips the friction model and gets the same result." The calculator holds the bounded cache at `PipeFlow.cs:20`, and the limit is set at `CachedFrictionModel.cs:17-19`. After more than 4096 distinct flows, a repeated flow may reach the friction model again. The "gets the same result" part still holds for the repository's friction models, which are deterministic.
   - **Fix:** Reword the summary's second sentence so it no longer says "every flow". For example: "Each calculator remembers friction factors for a limited number of flows at a Reynolds number of 2300 or more, so a repeated flow usually skips the friction model and gets the same result." Leave the number 4096 out, so it stays stated in one place.

**Tool calls:** none. The inherited context already held every caller, test and document in the set.

**Throwaway repositories:** none created.
