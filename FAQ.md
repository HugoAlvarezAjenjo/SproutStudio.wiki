# FAQ and Troubleshooting

| Problem | Go to |
|---|---|
| macOS won't open the app | [↓](#macos-says-the-app-cant-be-opened-or-is-damaged) |
| Windows warns about the installer | [↓](#windows-smartscreen-warns-about-the-installer) |
| A diagram doesn't render | [↓](#a-diagram-doesnt-render) |
| Double-click doesn't open SproutStudio | [↓](#double-clicking-a-puml-doesnt-open-sproutstudio) |
| `!include https://…` fails | [↓](#why-are-remote-includes-refused) |
| Layout differs from plantuml.com | [↓](#why-doesnt-it-use-graphviz) |

## macOS says the app "can't be opened" or is "damaged"

The app isn't signed. Right-click it → **Open**, once. Or:

```bash
xattr -dr com.apple.quarantine /Applications/SproutStudio.app
```

## Windows SmartScreen warns about the installer

The `.msi` isn't signed. **More info** → **Run anyway**.

## A diagram doesn't render

1. Open the [Problems Panel](Problems-Panel) (⌘6 / Ctrl+6). Click an error to go there.
2. Check for `@startuml` and `@enduml`.
3. Error on an `!include`? The path must be local, relative to the diagram.

## Double-clicking a `.puml` doesn't open SproutStudio

| System | Fix |
|---|---|
| macOS | Right-click a `.puml` → Get Info → Open with: SproutStudio → **Change All…** |
| Windows | Right-click → Open with → SproutStudio |
| Linux | Install the `.deb`. The `.tar.gz` adds no file associations |

## Why are remote `!include`s refused?

The app never goes online, so a diagram can't leak to a server or depend on one.

- Download the file next to your diagram, include it locally.
- Or use the bundled [libraries](Libraries).

## Why doesn't it use Graphviz?

- PlantUML's pure-Java layout (Smetana) runs inside the app. Nothing to install.
- Usual diagrams are fine.
- Layouts can differ a bit from plantuml.com. A few Graphviz-only features are missing.

## Where do I report a bug?

[Issues](https://github.com/HugoAlvarezAjenjo/SproutStudio/issues). Include:

- the version (welcome screen)
- your system
- the diagram, if you can
