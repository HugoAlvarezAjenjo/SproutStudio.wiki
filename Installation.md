# Installation

Download from the [latest release](https://github.com/HugoAlvarezAjenjo/SproutStudio/releases/latest).
Java and Git come inside the app.

| System | File | Install |
|---|---|---|
| macOS (Apple Silicon) | `SproutStudio-<version>.dmg` | Drag to Applications |
| Windows (x64) | `SproutStudio-<version>.msi` | Run it. No admin rights needed |
| Ubuntu, Debian… (x64) | the `.deb` | `sudo apt install ./sproutstudio_*.deb` |
| Other Linux (x64) | `SproutStudio-<version>-linux-x64.tar.gz` | Unpack, run `SproutStudio/bin/SproutStudio` |

## macOS

**First launch is blocked** (the app isn't signed):
right-click the app → **Open** → **Open**. Only once.

Or from a terminal:

```bash
xattr -dr com.apple.quarantine /Applications/SproutStudio.app
```

**Open `.puml` with a double-click:**
right-click a `.puml` → **Get Info** → Open with: **SproutStudio** → **Change All…**

## Windows

- **SmartScreen warning** (the installer isn't signed): **More info** → **Run anyway**.
- Adds a Start menu entry and a desktop shortcut.
- `.puml`, `.plantuml` and `.pu` open with SproutStudio.
- Files with Windows line endings (CRLF) keep them.

## Linux

| | `.deb` | `.tar.gz` |
|---|---|---|
| Menu entry and icon | ✓ | — |
| Opens `.puml` on double-click | ✓ | — |
| Uninstall | `sudo apt remove sproutstudio` | Delete the folder |

Move to Trash needs `gio` (GNOME has it, most KDE desktops too).

## One window, always

On every system, opening a diagram while SproutStudio runs uses the app that is already open.
No second copy starts.

## Keys on Windows and Linux

| macOS | Windows, Linux |
|---|---|
| ⌘ | Ctrl |
| ⌥ | Alt |

Building it yourself? See [Build and Run](Dev-Build-and-Run).
