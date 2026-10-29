# Outline

What the open file declares, as a tree. Click to jump.

**⌘7** (Ctrl+7), the list icon in the left stripe, or View → Show Outline Panel.

![The Outline panel](images/outline.png)

## What it lists

| Shows | Example |
|---|---|
| Participants, also used without declaring them | `Bank` in `A -> Bank` |
| Classes, inside their packages | `shop` ▸ `Order` |
| Procedures, macros, `$variables` | `!procedure $box()` |

Each entry has an icon for its kind, and the keyword in grey.

## Using it

| Do | Result |
|---|---|
| Click an entry | Selects the name in the editor. ⌥⌘← goes back |
| Click the arrow | Folds or unfolds that level |
| Header buttons | Expand all · Collapse all · Hide |
| Move the caret | The entry under it is highlighted |

## Several diagrams in one file

- One section per diagram: **DIAGRAM 1** + its `title`.
- The number matches the preview's "1 of N".
- Same name in two diagrams → listed in each.
- Names outside any diagram (`!procedure`, `!define`, `$variables`) → their own section on top.
- Clicking an entry doesn't change the diagram shown in the preview.

## Empty?

- Activity, Gantt and mindmap diagrams declare no names → "Nothing to outline".
- Needs a project folder open, like every side panel.
