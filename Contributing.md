# Contributing

Small mod, small rules.

## Workflow

1. Branch from `main`.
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

Tests live in `src/test/java` and cover parsers, cache and storage, retry and API
builders, commands, models, signs, updates, URL validation, GUI behavior, and i18n.

Before a release or a broad change, run the full build:

```powershell
.\gradlew.bat clean build --no-daemon
```

## UI changes

Attach a screenshot in the PR if you changed a GUI screen.

## Docs

User docs live on the [GitHub wiki](Home). Update the relevant wiki page if you add a command or config option.

The wiki is a separate Git repository. Editors with wiki access can publish it
with:

```powershell
git clone https://github.com/NtGitG/minecraft-ai-translator.wiki.git
cd minecraft-ai-translator.wiki
# edit, review, and commit the Markdown files
git push origin master
```

If you do not have wiki write access, describe the required documentation update
in the main pull request or open an issue.

## Release checklist

1. Keep `version` in `build.gradle` and `version` in
   `src/main/resources/mcmod.info` synchronized.
2. Run the full test and build command above.
3. Publish only `build/libs/MineGlot-<version>.jar`, never the `-dev`, `-thin`,
   or temporary pre-reobfuscation jar.
4. Verify the jar metadata and SHA-256 checksum.
5. Push the version commit, create tag `v<version>`, and publish a stable GitHub
   Release with the final jar attached.
6. Update the wiki and release links when user-facing behavior changes.
