# Preview and Export

The preview renders as you type. ⌘P (Ctrl+P) shows and hides it.

## Zoom and pan

- Mouse wheel zooms at the pointer; the − / + buttons and the percentage are in the toolbar.
- Drag with the left or middle button to pan. ⇧+wheel or a sideways trackpad swipe also pans.
- Double-click, or the fit button, fits the diagram to the window.

## Several diagrams in one file

When a file has more than one `@startuml … @enduml` block, the toolbar shows "1 of N" with arrows to move
between them. Clicking a problem in the [Problems Panel](Problems-Panel) switches to its diagram.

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
