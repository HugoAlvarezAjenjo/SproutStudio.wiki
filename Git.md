# Git

Git is built in (JGit), so you don't need `git` installed. It is local only: SproutStudio never pushes,
pulls or fetches.

![The Commit panel with change bars in the gutter](images/git-commit-window.png)

## Changes in the editor

Bars in the gutter compare the file with the last commit: green for added lines, blue for modified ones,
and a grey wedge where lines were deleted. Click a bar to see an inline diff of just that block, with
Rollback to put the committed version back in the editor (Undo in the toast brings yours back).
⌥⌘Z (Ctrl+Alt+Z), or Git → Rollback Lines, does the same for the block at the caret.

In the Project tree, names are blue when modified, green when added, red when unversioned and olive when
ignored.

## Commit panel

⌘0 (Ctrl+0), or the commit icon in the left stripe, opens it. ⌘K (Ctrl+K) jumps to the message.

- Tick the files, write a message and press Commit (⌘Enter / Ctrl+Enter).
- **Amend:** tick Amend to replace the last commit. It starts from that commit's message; with no files
  ticked it only rewords it.
- **Undo Last Commit:** the ↶ next to "Last: …", or the Git menu. The commit goes away and its changes
  come back to the list with its message; nothing changes on disk.
- **Rollback:** right-click a file to restore its last committed version. A new file only goes back to
  unversioned.
- **No repository yet?** The panel offers Create Git Repository, optionally with a starter `.gitignore`.

## Branches

The branch button in the status bar lets you switch branch, create one from the current commit (New
Branch…) or delete a merged one. Unsaved editor text is saved first. If a switch would overwrite
uncommitted changes, it is refused and nothing is lost; the menu then offers "Stash changes and switch".

## Stash

The box icon in the Commit panel puts uncommitted edits aside, and Pop brings them back later.

## Compare with HEAD

Git → Compare Diagram with HEAD, or double-click a modified file in the Commit panel, shows the committed
diagram and the current one side by side, sharing zoom and pan. The Text tab shows a unified diff with
old and new line numbers (also Git → Show Diff with HEAD).

![The committed diagram next to the working copy](images/git-compare.png)

## History

Git → Show History for Current File, or right-click a file in the tree, lists every commit of the file.
For each one you can see what it changed, or compare that version with today's, as diagrams or as text.

![The history of a file](images/git-history.png)
