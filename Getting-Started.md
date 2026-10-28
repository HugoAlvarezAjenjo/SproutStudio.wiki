# Getting Started

![The welcome screen](images/welcome.png)

The welcome screen offers three ways in, plus your recent projects:

- **Open folder:** opens a folder as a project, in Project mode.
- **Open file:** opens a single diagram.
- **New diagram:** starts from a blank diagram, or from a [template](Templates).

## Quick Preview

Double-click a `.puml` in Finder or File Explorer and SproutStudio shows the diagram at once, in a small
window without the editor. It refreshes by itself when the file changes, even if you edit it in another
program. Edit Diagram (⌘E / Ctrl+E) opens it in the full editor; ⌘W / Ctrl+W closes the window.

For double-click to work, the app has to be the default for `.puml` files; see
[Installation](Installation).

## Project mode

Open a folder (⌘O / Ctrl+O) to get the file tree, tabs, the editor and the live preview. The three
buttons at the right of the tab bar switch the layout:

| Layout | macOS | Windows, Linux |
|---|---|---|
| Editor only | ⌥⌘1 | Ctrl+Alt+1 |
| Editor and preview | ⌥⌘2 | Ctrl+Alt+2 |
| Preview only | ⌥⌘3 | Ctrl+Alt+3 |

The stripe on the left switches the side panel: Project, Find in Files, Commit and Templates.

## Your first diagram

1. Open a folder, then right-click in the Project tree → New Diagram….
2. Type `@st` and press Enter to pick a template, or write one yourself:

   ```plantuml
   @startuml
   actor Customer
   participant Shop
   Customer -> Shop: order pizza
   Shop --> Customer: pizza
   @enduml
   ```

3. The preview updates as you type. Errors show in the [Problems Panel](Problems-Panel).
4. Autosave is on, so there is nothing to save. To export, see [Preview and Export](Preview-and-Export).

A file can hold several `@startuml … @enduml` blocks; the preview shows one at a time, with arrows to
move between them.

## The command palette

Press Shift twice (or ⇧⌘P / Ctrl+Shift+P) to search every action, template, diagram in the project and
recent project by name. Recently used actions come first.

![The command palette](images/command-palette.png)
