# Navigation and Refactoring

Works on participants, classes, `!procedure`, `!function`, `!define` and `$variables`,
also through local `!include`s.

| Action | macOS | Windows, Linux | What it does |
|---|---|---|---|
| Go to Declaration | ⌘B, ⌘-click | Ctrl+B, Ctrl+click | Jumps to where it's declared. On `!include`, opens the file |
| Back / forward | ⌥⌘← / ⌥⌘→ | Ctrl+Alt+← / → | Through your jumps |
| Find Usages | ⌥F7 | Alt+F7 | Lists every use |
| Rename Symbol | ⇧F6 | Shift+F6 | Renames every use, in this file and its includes |
| Reformat Code | ⌥⌘L | Ctrl+Alt+L | Fixes spacing in the file or selection |

All of them are also in the editor's [right-click menu](Editor#right-click-menu).

## Rename

- Also renames in the diagrams that include this file.
- Refuses names that would break the diagram, and says why.

## Reformat

Touches only spacing PlantUML ignores. The diagram never changes.

- block indentation
- spaces around arrows
- class member visibility
- trailing spaces, blank lines

## Find in Files

**⇧⌘F** (Ctrl+Shift+F), or the search icon in the left stripe.

- Searches every diagram in the project.
- Match case · whole words · regex.
- Click a result → opens at that line.

To see everything a file declares at once, use the [Outline](Outline).
