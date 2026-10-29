# Releasing

## Checklist

1. `CHANGELOG.md`: rename `## Unreleased` to `## X.Y.Z`. The release notes are taken from that exact heading.
2. `build.gradle.kts`: set `appVersion` to `X.Y.Z`.
3. Commit, push `main`, wait for CI green on all three systems.
4. Tag and push:

   ```bash
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

## What the tag triggers

`.github/workflows/release.yml`:

```
tag vX.Y.Z
  ├─ test + build on macOS    → SproutStudio-X.Y.Z.dmg (Apple Silicon)
  ├─ test + build on Windows  → SproutStudio-X.Y.Z.msi (x64)
  └─ test + build on Linux    → .deb + SproutStudio-X.Y.Z-linux-x64.tar.gz
                │
                ▼
   all passed? → one GitHub Release with the four files
```

- One system failing doesn't cancel the others, but nothing is published unless all pass.
- No CHANGELOG section for the version → GitHub's generated notes.

## Version numbers

- `MAJOR.MINOR.PATCH`, MAJOR ≥ 1 (a macOS packaging rule).
- The tag sets the version of the built files.

## When the release fails

| Situation | Do |
|---|---|
| Failed **before** a Release exists | Nobody downloaded anything. Fix, commit, move the tag (below) |
| A Release is **already published** | Don't move the tag. Ship `X.Y.Z+1` |

Move the tag:

```bash
git tag -f vX.Y.Z
git push origin :refs/tags/vX.Y.Z   # delete it on GitHub
git push origin vX.Y.Z
```

A test that fails only sometimes (usually on Windows) → re-run that job.
