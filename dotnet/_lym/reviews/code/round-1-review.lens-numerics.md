```yaml
lens: numerics
outcome: reported
```

Task: review the diff through the numerics lens, read-only.

**List: each numeric path, the case I ran, the result**
- **`Save` binding of the four doubles** (`src/LymCsharp.Reporting/PipeFlowSolutionStore.cs:38-42`): `1.0 / 3.0` is passed as a `double` with no cast, text formatting or arithmetic. Correct.
- **Column type** (`PipeFlowSolutionStore.cs:81-87`): the four numeric columns are `REAL`, an 8-byte float, so no precision is lost. Correct.
- **`Find` reads** (`PipeFlowSolutionStore.cs:64-69`): `GetDouble` at ordinals 0, 1, 3 and 4 matches the `SELECT` order and the record's named arguments. No values are swapped. Correct.
- **Zero, negative and very small values**: these are stored as given. If SQLite normalises `-0.0` to `0.0`, the record still compares equal, because `double.Equals` treats the two as equal. Correct.
- **Infinity**: from my knowledge of SQLite, not run here, a `REAL` column holds infinity and returns it, and `NOT NULL` does not reject it. No defect seen.
- **NaN**: the provider assembly holds `CannotStoreNaN`, with the text "Cannot store 'NaN' values.", so `Save` should raise an error instead of storing a wrong value. I inferred this from the assembly strings and did not run it. `PipeFlowCalculator` reaches NaN only from impossible input, such as a zero-diameter pipe (`src/LymCsharp.Hydraulics/PipeFlow.cs`, `Reynolds`). The repository's rules ask for no guard there. Not a defect.
- **Units**: the column names `velocity_metres_per_second` and `pressure_drop_pascals` match the record's properties. Reynolds number and friction factor are dimensionless, and nothing is converted. Correct.
- **Physical range**: the store accepts any `PipeFlowSolution` as an internal type, and the rules forbid a second check. Not a defect.
- **Exact floating-point comparison in the test** (`tests/LymCsharp.Hydraulics.Tests/PipeFlowSolutionStoreTests.cs:20-28`): exact equality is right for storage without arithmetic. `1.0 / 3.0` would expose storage as a 4-byte float or as shortened text. Correct.

**Findings**

None.

**Tool calls**

None. I created no throwaway repository.
