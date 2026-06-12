# Contributing

Small mod, small rules.

## Workflow

1. Branch from `main` (or `optimisation` if that is your active dev branch).
2. Keep commits focused.
3. Compile (and run tests if you touched core logic).
4. Open a PR with what changed and how you tested it.

## Minimum check

```powershell
.\gradlew.bat compileJava --no-daemon
```

## If you changed logic

```powershell
.\gradlew.bat test --no-daemon
```

Tests live in `src/test/java` (parser, cache, storage, retry, API builders).

## UI changes

Attach a screenshot in the PR if you changed a GUI screen.

## Docs

User docs live on the [GitHub wiki](Home). Update the relevant wiki page if you add a command or config option.

Publish local wiki sources with:

```powershell
.\scripts\publish-wiki.ps1
```
