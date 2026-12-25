```yaml
lens: code-affected-set
outcome: reported
```

Task: the `code-affected-set` lens, covering what the diff forces outside the lines it touches.

**List: per change, the set found**

1. **`Riok.Mapperly` reference in `LymCsharp.Units.csproj`**
   - Projects that reference it: `LymCsharp.Hydraulics`, `LymCsharp.Reporting`, `LymCsharp.Regression`, `LymCsharp.Units.Tests`, `LymCsharp.Units.SlowTests` and `LymCsharp.Hydraulics.Tests` directly, and `LymCsharp.Regression.Tests` transitively. Covered.
     - `suppressParent` is `All` in `src/LymCsharp.Units/obj/project.assets.json`.
     - A search for Mapperly in the source and test trees found it in no consumer's `project.assets.json`, only in their `dgspec.json` files, which describe the Units project itself.
   - Built output: covered. No file under any `bin` directory contains "Riok", and `LymCsharp.Units.deps.json` lists no package.
   - `Directory.Build.props` and `LymCsharp.sln`: covered. There is no central package management to update and no new project to register.
   - README build instructions (`README.md`, "Build and test there with `dotnet build` and `dotnet test`"): covered, still true. The test projects already restored packages from NuGet.
2. **New type `QuantityRecord`**
   - Callers and readers: only `QuantityMapper.cs` and `QuantityMapperTests.cs`. Covered.
   - No existing symbol has the name, and no fixture or baseline holds its shape.
3. **New extension method `QuantityMapper.ToRecord`**
   - Callers: only `QuantityMapperTests.cs`. Covered.
   - `Quantity` declares no `ToRecord` member that would hide it. `Quantity` itself is unchanged, so its existing users and tests are unaffected.
4. **Docs describing the library**
   - `README.md`, "`LymCsharp.Units`: unit conversion for pressure, length and flow.": covered. The line is a one-line purpose statement and stays true. Earlier additions such as `Quantity.Parse` are not listed there either.
5. **Rule documents**
   - The repository tracks no `PATTERN.md`, `pattern/` directory or `CLAUDE.md`, and this round's directive declares no PATTERN changes. Nothing to land.
   - The untracked `CLAUDE.local.md` holds only working rules for agents, and none describes the changed code.
6. **Stencils**
   - The diff changes none.
7. **Commit message (`8b21a13`)**
   - One title line that matches the diff. It has no trailers, agreement claims or figures, and none is required: this is no bug fix, and no existing check is loosened.

**Findings**

None.

**Tool calls**

None made; the inherited context held the whole set. No throwaway repository was created.
