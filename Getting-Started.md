# Getting Started

![The welcome screen](images/welcome.png)

## Two ways to work

| | Quick Preview | Project mode |
|---|---|---|
| **For** | Looking at one diagram | Writing and organising diagrams |
| **Open with** | Double-click a `.puml` | **Open folder** (⌘O) |
| **You get** | The diagram, nothing else | Tree, tabs, editor, preview, Git |
| **Refreshes** | When the file changes on disk | As you type |
| **Go further** | **Edit Diagram** (⌘E) | — |

## The project window

![The project window](images/workspace.png)

**Left stripe**, top to bottom. Click again to hide the panel.

| Panel | What's in it | macOS | Windows, Linux |
|---|---|---|---|
| Project | The file tree | ⌘1 | Ctrl+1 |
| Find in Files | Search the whole project | ⇧⌘F | Ctrl+Shift+F |
| Commit | Changes, commit, stash | ⌘0 | Ctrl+0 |
| [Outline](Outline) | What the file declares | ⌘7 | Ctrl+7 |
| [Templates](Templates) | Blocks to insert | — | — |

**Layout buttons**, right end of the tab bar:

| Layout | macOS | Windows, Linux |
|---|---|---|
| Editor only | ⌥⌘1 | Ctrl+Alt+1 |
| Editor and preview | ⌥⌘2 | Ctrl+Alt+2 |
| Preview only | ⌥⌘3 | Ctrl+Alt+3 |

**Bottom:** the [Problems panel](Problems-Panel) and the status bar (Git branch, problem count).

## Your first diagram

1. **Open folder** (⌘O).
2. Right-click the tree → **New Diagram…**
3. Type `@st` → Enter → pick a [template](Templates). Or write:

   ```plantuml
   @startuml
   actor Customer
   Customer -> Shop: order pizza
   Shop --> Customer: pizza
   @enduml
   ```

4. The preview follows as you type.
5. Nothing to save: autosave is on.

One file can hold several `@startuml … @enduml` blocks. The preview shows one at a time, with arrows.

## The command palette

**Shift Shift** (or ⇧⌘P) finds anything:

- actions
- templates
- diagrams in the project
- recent projects

Recent actions come first.

![The command palette](images/command-palette.png)

## Right-click everywhere

Every area has its own menu, with the shortcut next to each entry:

| Right-click on | You get |
|---|---|
| The editor | Navigation, code, find, Git, export, clipboard. See [Editor](Editor#right-click-menu) |
| A file or folder | Create, copy path, export, Git, rename, trash. See [Project Tree](Tabs-and-Project-Tree#right-click-menu) |
| A tab | Close variants, copy path, show in Finder |
| A file in the Commit panel | Open, compare, history, rollback |
