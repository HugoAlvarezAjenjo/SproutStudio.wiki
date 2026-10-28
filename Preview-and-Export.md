# Preview and Export

The preview renders as you type. ⌘P (Ctrl+P) shows and hides it.

## Zoom and pan

- Mouse wheel zooms at the pointer; the − / + buttons and the percentage are in the toolbar.
- Drag with the left or middle button to pan. ⇧+wheel or a sideways trackpad swipe also pans.
- Double-click, or the fit button, fits the diagram to the window.

## Several diagrams in one file

When a file has more than one `@startuml … @enduml` block, the toolbar shows "1 of N" with arrows to move
between them. Clicking a problem in the [Problems Panel](Problems-Panel) switches to its diagram.

## Diagram theme

The palette button in the toolbar lists the themes that come with PlantUML (`cerulean`, `sketchy`,
`spacelab`…). Picking one writes `!theme <name>` into the diagram shown, or replaces the one it already
has; Default removes it. It is a normal edit of the file, so ⌘Z (Ctrl+Z) undoes it, and exports and
plantuml.com see the same theme. In a file with several diagrams it changes only the one on screen. The
button is greyed out while the file has no complete `@startuml … @enduml` block.

## Dark diagram

The sun/moon button in the toolbar (or View → Dark Diagram Preview) recolours the diagram dark. It is
independent of the editor theme, and exports and copies always keep the original colours. The default is
in [Settings](Settings) → Appearance.

![The same diagram with the dark preview](images/workspace-dark-diagram.png)

## Export and copy

- **Export** (download button): SVG, PNG or PDF. The PDF is vector, with real selectable text.
- **Copy** (📋 button): copies the picture to the clipboard, ready to paste into a document.

## How it renders

PlantUML runs inside the app with its pure-Java layout engine, Smetana. There is no Graphviz, no server
and no network call. A diagram that relies on a Graphviz-only feature may lay out a bit differently from
plantuml.com; see the [FAQ](FAQ).
