# Installation

Download the installer for your system from the
[latest release](https://github.com/HugoAlvarezAjenjo/SproutStudio/releases/latest). The app ships its
own Java runtime and Git library, so there is nothing else to install.

## macOS

1. Download `SproutStudio-<version>.dmg` and drag SproutStudio to Applications. The build is native
   Apple Silicon (arm64).
2. The app is not signed, so macOS blocks the first launch. Right-click the app → Open → Open. You only
   need to do this once. From a terminal you can do the same with:

   ```bash
   xattr -dr com.apple.quarantine /Applications/SproutStudio.app
   ```

3. To open diagrams with a double-click: in Finder, right-click any `.puml` → Get Info → "Open with:
   SproutStudio" → Change All….

## Windows

1. Download `SproutStudio-<version>.msi` (x64) and run it. It installs for your user only, without
   administrator rights, and adds a Start menu entry and a desktop shortcut.
2. The installer is not signed, so SmartScreen warns the first time: More info → Run anyway.
3. `.puml`, `.plantuml` and `.pu` files open with SproutStudio.

Shortcuts use Ctrl where macOS uses ⌘ and Alt where it uses ⌥. Files saved with Windows line endings
(CRLF) keep them.

## Linux

Builds are x64.

**Ubuntu, Kubuntu, Debian and derivatives:** download the `.deb` and install it with apt, which also pulls
in its dependencies:

```bash
sudo apt install ./sproutstudio_*.deb
```

SproutStudio appears in the applications menu, and `.puml`, `.plantuml` and `.pu` files open with it.
`sudo apt remove sproutstudio` uninstalls it.

**Other distributions (Fedora, Arch…):** download `SproutStudio-<version>-linux-x64.tar.gz`, unpack it
anywhere and run `SproutStudio/bin/SproutStudio`. It brings its own Java, but no menu entry or file
associations.

Shortcuts use Ctrl and Alt, as on Windows. Move to Trash needs `gio`, which GNOME ships and most KDE
desktops have too.

## Build from source

You need JDK 21 (Amazon Corretto 21 works). Gradle comes with the wrapper.

```bash
./gradlew createDistributable   # the app folder, in build/compose/binaries/main/app/
./gradlew packageDmg            # macOS installer
./gradlew packageMsi            # Windows installer, in build/compose/binaries/main/msi/
./gradlew packageDeb            # Linux .deb, in build/compose/binaries/main/deb/ (needs fakeroot and dpkg-dev)
```

On macOS you can install the built app directly:

```bash
cp -R build/compose/binaries/main/app/SproutStudio.app /Applications/
```

Local builds use the version in `build.gradle.kts`; override it with `-PappVersion=1.4.0`.
