# FAQ and Troubleshooting

## Why are remote `!include`s refused?

SproutStudio is 100% offline: it never makes network calls, so a diagram can't leak to, or depend on,
a server. `!include https://…` and `!includeurl` are refused with an error. Download the file next to
your diagram and include it locally, or use the bundled [libraries](Libraries) (C4, AWS, Azure and the
rest of the stdlib).

## Why doesn't it use Graphviz?

PlantUML runs inside the app with its pure-Java layout engine, Smetana, so there is nothing to install.
Smetana handles the usual diagrams, but layouts can differ slightly from a Graphviz-based renderer like
plantuml.com, and a few Graphviz-only features may not be available.

## macOS says the app "can't be opened" or is "damaged"

The app is not signed. Right-click it → Open the first time, or run:

```bash
xattr -dr com.apple.quarantine /Applications/SproutStudio.app
```

## Windows SmartScreen warns about the installer

The `.msi` is not signed. Click More info → Run anyway.

## A diagram doesn't render

1. Open the [Problems Panel](Problems-Panel) (⌘6 / Ctrl+6): it lists every error with its line, and
   clicking one takes you there.
2. Check the file has `@startuml` and `@enduml`.
3. If the error points at an `!include`, check the path is local and relative to the diagram.

## Double-clicking a `.puml` doesn't open SproutStudio

On macOS, set it as the default app: right-click a `.puml` → Get Info → "Open with: SproutStudio" →
Change All…. On Windows, the installer registers `.puml`, `.plantuml` and `.pu`; if another app took
them over, choose SproutStudio in "Open with".

## Where do I report a bug?

In the [issues](https://github.com/HugoAlvarezAjenjo/SproutStudio/issues). Include the version (on the
welcome screen), your system and, if you can, the diagram.
