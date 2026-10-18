# Navigation and Refactoring

These work on participants, classes, `!procedure`, `!function`, `!define` and `$variables`, also across
local `!include`s.

## Go to Declaration

⌘B or ⌘-click (Ctrl+B or Ctrl+click) jumps to where the symbol at the caret is declared, also in included
files. On an `!include` line it opens that file. ⌥⌘← / ⌥⌘→ (Ctrl+Alt+← / Ctrl+Alt+→) go back and forward
through your jumps.

## Find Usages

⌥F7 (Alt+F7) lists every usage of the symbol at the caret.

## Rename Symbol

⇧F6 (Shift+F6) renames every usage at once, in the current file, in the files it includes and in the
diagrams that include it. Names that would break the diagram are refused, with the reason.

## Reformat Code

⌥⌘L (Ctrl+Alt+L) reformats the file, or only the selection: block indentation, spaces around arrows,
member visibility in classes, trailing spaces and blank lines. It only touches whitespace that PlantUML
ignores, so the diagram never changes.

## Find in Files

⇧⌘F (Ctrl+Shift+F), or the search icon in the left stripe, searches every diagram in the project, with
match case, whole words and regex. Click a result to open it at that line.
