```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the one proposal carried out (F1, the README lock-file sentence).

no findings

I tried these cases against the new sentence, and none breaks it:
- **A reference added or removed in `src`:** the solution-level `dotnet restore` in `dotnet/` covers the dependent test projects, and "the files it changes" includes their lock files.
- **A version edit in `Directory.Packages.props`:** this is "a change to a package".
- **A new lock file:** a new project brings a package or a project reference in all but the trivial case, and a reader would count the created file among those restore changes.

These rest on reading the project files and on NuGet behaviour as I know it. I ran no restore.

Tool calls: none.
