# Git

Built in. No `git` install needed. Local only: never pushes, pulls or fetches.

![The Commit panel with change bars in the gutter](images/git-commit-window.png)

## Changes in the editor

**Gutter bars** compare with the last commit:

| Bar | Meaning |
|---|---|
| Green | Added lines |
| Blue | Changed lines |
| Grey wedge | Deleted lines |

- Click a bar → inline diff + **Rollback** for that block. Undo in the toast brings yours back.
- **⌥⌘Z** (Ctrl+Alt+Z): roll back the block at the caret.

**Tree colours:**

| Colour | Status |
|---|---|
| Blue | Modified |
| Green | Added |
| Red | Not in Git |
| Olive | Ignored |

## Commit panel

**⌘0** (Ctrl+0). **⌘K** (Ctrl+K) jumps to the message.

| Do | How |
|---|---|
| Commit | Tick files, write the message, **⌘⏎** (Ctrl+Enter) |
| Fix the last commit | Tick **Amend**. No files ticked = only reword |
| Undo the last commit | **↶** next to "Last: …". Changes come back, disk untouched |
| Restore a file | Right-click → **Rollback…** |
| Put edits aside | Box icon → Stash. **Pop** brings them back |
| No repository yet | **Create Git Repository**, optional starter `.gitignore` |

Right-click a file: Open · Compare with HEAD · Show Diff · History · Rollback…

## Branches

Branch button in the status bar:

- switch branch
- **New Branch…** from the current commit
- delete a merged branch

A switch that would overwrite your changes is refused, nothing is lost.
The menu then offers **Stash changes and switch**.

## Compare with HEAD

Git → Compare Diagram with HEAD, or double-click a file in the Commit panel.

- **Diagram tab:** old and new side by side, same zoom and pan.
- **Text tab:** unified diff with line numbers.

![The committed diagram next to the working copy](images/git-compare.png)

## History

Git → Show History, or right-click a file.

- Every commit of the file.
- Per commit: what it changed, or compare with today. As diagrams or text.

![The history of a file](images/git-history.png)
