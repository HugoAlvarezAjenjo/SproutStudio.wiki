# Project Tree and Tabs

## Project tree

**⌘1** (Ctrl+1) shows or hides it.

- Diagrams have their own icon.
- In a Git repository, names are coloured by [status](Git#changes-in-the-editor).
- Open tabs follow renames and moves.

| Do | Result |
|---|---|
| Drag a file onto a folder | Moves it |
| Drop on the project row or empty space | Moves it to the top |
| ⌥⌘Y (Ctrl+Alt+Y) | Refreshes the tree |

### Right-click menu

| On a file | On a folder | On the project folder |
|---|---|---|
| Open | — | — |
| New Diagram… · New Folder… | New Diagram… · New Folder… | New Diagram… · New Folder… |
| Copy Path · Copy Relative Path · Duplicate | Copy Path · Copy Relative Path | Copy Path |
| Export ▸ Copy Image, SVG, PNG, PDF | — | — |
| Compare with HEAD · Show Diff · History · Rollback… | — | — |
| Add to .gitignore | Add to .gitignore | — |
| — | Expand All · Collapse All | Expand All · Collapse All · Refresh Files |
| — | Open in Terminal | Open in Terminal |
| Rename… · Show in Finder · Move to Trash | Rename… · Show in Finder · Move to Trash | Show in Finder |

Notes:

- **Git entries** only in a repository. Rollback only when the file has changes.
- **Copy Relative Path** uses `/` on every system. Handy for `!include`.
- **Duplicate** makes `name-copy.puml`, unsaved edits included, and opens it.
- **Export** works without opening the file. An open tab's unsaved text is what gets exported.
  A file with several diagrams exports the first one.
- **Show in Finder** is Show in Explorer on Windows and Open Containing Folder on Linux.
- **Move to Trash** never deletes for good (Recycle Bin on Windows).

## Tabs

| Do | Result |
|---|---|
| Drag a tab | Reorders. Hold at the edge to scroll |
| × or middle-click | Closes. Asks first if unsaved |
| Right-click | The tab menu |

**Tab menu:**

- Close (⌘W) · Close Others · Close to the Left · Close to the Right · Close All
- Copy Path · Show in Finder

Entries that would do nothing are hidden. Closing several tabs asks once about the unsaved ones.

## Session

[Settings](Settings) → General → **Restore session** (on by default):
projects reopen with their tabs and caret.
