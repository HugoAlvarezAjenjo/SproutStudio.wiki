# Testing

```bash
./gradlew test                                   # everything
./gradlew test --tests '*OutlineTest'            # one class
```

## Kinds of test

| Kind | For | Tool |
|---|---|---|
| Unit | `domain`, `services`, pure helpers | `kotlin.test` |
| ViewModel | each feature's state | `runTest` |
| Render | real PlantUML in-process | `RenderService` |
| UI | clicks and keys on real screens | `runComposeUiTest` (v2 API) |
| Snapshot | how a screen looks | `UiSnapshotTest`, `GitSnapshotTest` → `build/ui-snapshots/*.png` |
| Architecture | the layer rules | `ArchitectureTest` |

Look at the snapshots when you change the UI. The wiki screenshots come from there.

## Fixing a bug

1. Write a test that reproduces it.
2. Turn the fix off: the test must fail **with the user's error**.
3. Turn the fix on: the test passes.

## Rules that keep CI green

| Do | Don't |
|---|---|
| Render off-screen through `Offscreen` | Render from the test thread, or use `Dispatchers.Unconfined` |
| Poll with a timeout (`waitUntil`, loop up to 5 s) | `delay(…)` and hope. Fixed waits only to prove something *doesn't* happen |
| Wait for a button to be **enabled** before clicking | Click as soon as it appears |
| Make Git test repos with `TestRepos` | Plain `git init` (Windows `autocrlf` changes the text) |
| Use absolute paths in expected values | Compare with `/tmp/a.puml` (it's `C:\tmp\a.puml` on Windows) |

**`UncaughtExceptionsBeforeTest`?** Not that test's fault. An earlier test left a coroutine failing.
The real error is under "Suppressed".

## CI

`.github/workflows/ci.yml` on every push and pull request:

| System | Notes |
|---|---|
| macOS | |
| Windows | Slowest: timing bugs show up here first |
| Ubuntu | Under Xvfb |

On failure:

- the log prints the full stack, causes included;
- the HTML report is the `test-report-<os>` artifact (kept 7 days).

Next: [Releasing](Dev-Releasing).
