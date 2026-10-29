# Editor

## Completion

Suggestions show as you type. **⌃Space** (Ctrl+Space) asks for them.

| You type | You get |
|---|---|
| Start of a line | Keywords for this diagram type. Initials work: `sp` → `Sequence.puml` |
| A name | Your participants and classes |
| `!theme ` | Theme names |
| `#` | Colours |
| `!include ` | Local files, one folder at a time |
| `!include <` | Bundled [libraries](Libraries) |
| `@st` + Enter | [Templates](Templates) |

## Typing helpers

| Type | Result |
|---|---|
| `{` `(` `[` `"` | The closer is added |
| The closer, just before an added one | Steps over it |
| Backspace on a fresh pair | Removes both |
| A bracket over a selection | Wraps it |
| Enter after `alt`, `loop`, `if`, `{` | Indents one level |
| `end`, `else`, `}` | Snaps back one level |
| Enter between `{` and `}` | `}` on its own line, caret inside |

## Line actions

| Action | macOS | Windows, Linux |
|---|---|---|
| Comment lines | ⌘/ | Ctrl+/ |
| Block comment `/' '/` | ⌥⌘/ | Ctrl+Alt+/ |
| Duplicate line | ⌘D | Ctrl+D |
| Move lines up / down | ⌥↑ / ⌥↓ | Alt+↑ / Alt+↓ |
| Indent / outdent | ⇥ / ⇧⇥ | Tab / Shift+Tab |
| Undo / redo | ⌘Z / ⇧⌘Z | Ctrl+Z / Ctrl+Shift+Z |

Undo is one step per command. Typing is grouped. Caret and selection come back too.

## Folding

| Action | macOS | Windows, Linux |
|---|---|---|
| Fold / unfold block | ⌘- / ⌘= | Ctrl+- / Ctrl+= |
| Fold / unfold all | ⇧⌘- / ⇧⌘= | Ctrl+Shift+- / Ctrl+Shift+= |

Or click the ▾ ▸ in the gutter.

## Find and replace

| Action | macOS | Windows, Linux |
|---|---|---|
| Find | ⌘F | Ctrl+F |
| Find and replace | ⌘R | Ctrl+R |
| Next / previous | ⏎ / ⇧⏎ | Enter / Shift+Enter |
| Close | Esc | Esc |

Bar toggles: **Cc** match case · **W** whole words · **.\*** regex (`$1` in the replacement).

Whole project: [Find in Files](Navigation-and-Refactoring#find-in-files).

## Selecting

Drag past the top or bottom edge: the text scrolls and the selection keeps growing.
The further out, the faster.

## Right-click menu

Right-click moves the caret to that spot, unless you click inside the selection.

| Group | Entries |
|---|---|
| Navigation (on a symbol) | Go to Declaration · Find Usages · Rename Symbol… |
| Code | Comment · Reformat Code · Fold · Unfold |
| Find | Find… · Replace… · Find in Files (starts with the selection) |
| Git (in a repository) | Rollback Lines (on a change) · Compare with HEAD · Show History |
| Diagram | Copy Diagram Image · Export ▸ SVG, PNG, PDF |
| Clipboard | Cut · Copy · Paste · Select All |

Copy and Export use the diagram shown in the preview.

## Soft wrap

**⌥Z** (Alt+Z): long lines wrap instead of scrolling sideways. The file doesn't change.
Default in [Settings](Settings) → Editor.

## Saving

| | |
|---|---|
| Autosave | On. One second after you stop typing, and on tab or app switch |
| Turn off | File → Save Automatically, or [Settings](Settings) |
| Save / Save as | ⌘S / ⇧⌘S (Ctrl+S / Ctrl+Shift+S) |
