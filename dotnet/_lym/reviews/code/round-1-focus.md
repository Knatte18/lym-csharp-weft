---
round: 1
focus:
  - "CachedFrictionModel.cs, class summary: the throws sentence with its exception cref was reworded into a precondition. Does the summary still state the behaviour the goal says to keep for a non-positive Reynolds number, does it follow the repository's doc-comment convention, and was this edit needed for the summary update the goal asks for?"
  - "CachedFrictionModel.cs, summary claims against MemoryCache 10.0.16 semantics: what happens to a new entry when the cache is at its size limit, when does compaction run, and can concurrent callers reach the inner model more than once for one key? Do the wording on the bound, on reaching the inner model again, on returning the same value and on thread safety all hold?"
  - "CachedFrictionModel.cs, FrictionFactor: the factory lambda now reads the method parameters and ignores the cache key. Check the cost this adds on the repeated-call path the cache exists for, and whether a form without it is available."
  - "CachedFrictionModel.cs: MemoryCache is disposable where the replaced dictionary was not. Settle whether the class's ownership of it needs handling under the repository's rules."
  - "LymCsharp.Hydraulics.csproj: is the package reference declared the way this repository declares package references (central versions, lock files, item group layout)?"
  - "CachedFrictionModelTests.cs, the new over-limit case: does it exercise what its name says, stay independent of which entries are evicted and when, and can it fail if the cache returns a wrong factor?"
---

Seeded from the goal in the decision record and the diff `dd081075..HEAD` (one commit, three files). The record holds no rulings, and there is no plan in the diff's answer key beyond the goal text. These entries say where to look and reach no verdict.
