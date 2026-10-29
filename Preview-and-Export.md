# Preview and Export

Renders as you type. **⌘P** (Ctrl+P) shows or hides it.

## Moving around

| Do | Result |
|---|---|
| Wheel | Zoom at the pointer |
| Drag (left or middle button) | Pan |
| ⇧+wheel, sideways swipe | Pan |
| Double-click, or the fit button | Fit to window |
| − / + in the toolbar | Zoom out / in |

## Toolbar

| Button | What it does |
|---|---|
| ‹ 1 of N › | Switch diagram, when the file has several |
| Palette | Diagram theme: writes `!theme <name>` into the diagram shown. Default removes it |
| Sun / moon | Dark preview. Only on screen: exports keep the real colours |
| Download | Export ▸ SVG, PNG, PDF |
| Clipboard | Copy the image, ready to paste |

**Theme menu:**

- Ticks the theme in use.
- Scrolls through all the PlantUML themes.
- It's a normal edit: ⌘Z undoes it.
- Greyed out until the file has a complete `@startuml … @enduml`.

![The same diagram with the dark preview](images/workspace-dark-diagram.png)

## Export

| Format | Notes |
|---|---|
| SVG | Vector |
| PNG | Image |
| PDF | Vector, selectable text |

Also from the [project tree](Tabs-and-Project-Tree#right-click-menu) and the
[editor menu](Editor#right-click-menu).

## How it renders

- PlantUML runs inside the app.
- Layout: Smetana, pure Java. No Graphviz.
- No server, no network.
- A few layouts may differ from plantuml.com. See the [FAQ](FAQ#why-doesnt-it-use-graphviz).
