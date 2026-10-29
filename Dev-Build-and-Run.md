# Build and Run

## You need

- **JDK 21** (Amazon Corretto 21 works)
- Nothing else: Gradle comes with the wrapper

macOS:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
```

## Everyday commands

| Command | Does |
|---|---|
| `./gradlew run` | Starts the app (welcome screen) |
| `./gradlew test` | All tests. UI screenshots → `build/ui-snapshots/` |
| `./gradlew compileKotlin` | Just compile, fastest check |
| `./gradlew createDistributable` | The app → `build/compose/binaries/main/app/` |

## Installers

| Command | Output | Run on |
|---|---|---|
| `./gradlew packageDmg` | `.dmg` | macOS |
| `./gradlew packageMsi` | `.msi` → `build/compose/binaries/main/msi/` | Windows |
| `./gradlew packageDeb` | `.deb` → `build/compose/binaries/main/deb/` | Linux, needs `fakeroot` and `dpkg-dev` |

Install a local build on macOS:

```bash
cp -R build/compose/binaries/main/app/SproutStudio.app /Applications/
```

## Version

- Default: `appVersion` in `build.gradle.kts`.
- Override: `-PappVersion=1.4.0`.

## App icon

`src/main/resources/icon.png`, square, 1024×1024.

| System | Uses |
|---|---|
| macOS | converted to `.icns` |
| Windows | converted to `.ico` |
| Linux | the PNG |

Next: [Architecture](Dev-Architecture).
