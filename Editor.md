# Editor

## Completion

Suggestions appear as you type and know the diagram you are in. They include:

- keywords for the current diagram type, also matched by initials (`sp` → `Sequence.puml`);
- your own participants and classes;
- `!theme` names, and colours after `#`;
- local files after `!include `, one folder at a time;
- the bundled libraries after `!include <` (see [Libraries](Libraries)).

⌃Space (Ctrl+Space on Windows) shows the suggestions at any time. `@st` + Enter offers the
[templates](Templates).

## Brackets and quotes

Typing `{`, `(`, `[` or `"` adds the closer. As in VS Code:

- typing the closer steps over it, but only over closers the editor added itself, so typing `)` in front
  of a `)` that was already in the file types a new one;
- Backspace on a pair that was just added removes both halves;
- typing one over a selection wraps the selection.

## Indent

Enter indents smartly: `alt`, `loop`, `if`, `{` and similar open a level, and `end`, `else` and `}` snap
back. Enter between `{` and `}` puts the closing brace on its own line with the caret indented between.
⇥ / ⇧⇥ indent and outdent the selected lines.

## Editing lines

| Action | macOS | Windows, Linux |
|---|---|---|
| Comment / uncomment lines | ⌘/ | Ctrl+/ |
| Block comment `/' '/` | ⌥⌘/ | Ctrl+Alt+/ |
| Duplicate line | ⌘D | Ctrl+D |
| Move lines up / down | ⌥↑ / ⌥↓ | Alt+↑ / Alt+↓ |

## Folding

Click the ▾ ▸ chevrons in the gutter, or use ⌘- / ⌘= (Ctrl+- / Ctrl+=) for the block at the caret and
⇧⌘- / ⇧⌘= (Ctrl+Shift+- / Ctrl+Shift+=) for all blocks.

## Soft wrap

View → Soft Wrap (⌥Z / Alt+Z, or the command palette) makes long lines continue on the next row instead
of scrolling sideways. Only the display changes; the file keeps its lines. A wrapped line shows its
number, error dot and fold chevron on its first row, and the current-line highlight covers all its rows.
The default is in [Settings](Settings) → Editor.

## Find and replace

⌘F / Ctrl+F finds, ⌘R / Ctrl+R finds and replaces. The bar has Cc (match case), W (whole words) and .*
(regex; use `$1` for groups in the replacement). Enter / ⇧Enter (or ⌘G / ⇧⌘G) go to the next and previous
match; Esc closes the bar. To search the whole project, see
[Find in Files](Navigation-and-Refactoring#find-in-files).

## Undo and redo

⌘Z / ⇧⌘Z (Ctrl+Z / Ctrl+Shift+Z). Every command (reformat, move, comment, duplicate, completion, palette
actions) is its own step; typing is grouped like in IntelliJ. Undo also restores the caret and the
selection.

## Saving

Autosave is on by default: diagrams are saved a second after you stop typing, and when you switch tab or
app. Turn it off in File → Save Automatically or in [Settings](Settings). ⌘S / ⇧⌘S (Ctrl+S /
Ctrl+Shift+S) save and save as.

The editor font size is in [Settings](Settings) → Editor.
