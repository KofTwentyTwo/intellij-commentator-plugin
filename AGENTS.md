# intellij-commentator-plugin

Level: Installed by others

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/java.md`, `code/kotlin.md`.

## Commands

```bash
./gradlew test buildPlugin
```

## Map

`src/` holds IntelliJ actions and resources. `build.gradle.kts` configures the plugin build.

## Traps

Test comment formatting against Java source fixtures. Keep plugin identifiers stable for existing installations.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
