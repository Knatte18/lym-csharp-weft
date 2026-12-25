---
round: 1
focus:
  - "PipeFlowSolutionStore.Save and Find: does every value a PipeFlowSolution can hold round-trip, including non-finite doubles (check how SQLite binds them against the NOT NULL columns) and every FlowRegime value?"
  - "PipeFlowSolutionStore constructor and Dispose: is the connection released when opening or table creation fails, and does Dispose give up the database as the class comments say, given the provider's connection pooling with a file connection string?"
  - "PipeFlowSolutionStoreTests against the decision record's Goal: do the tests show each required behaviour (read back equal, replace under the same name, unknown name gives null) through the native SQLite library, and would each fail if that behaviour broke?"
  - "Comments, commit message, the README line and the package reference: do they follow the repository's own rules and match what the code does?"
---
The diff is one commit over four files, and there is no plan, so the decision record's Goal is the whole answer key.
The entries above name the places where behaviour depends on the SQLite provider and so is not evident from the C# alone.
