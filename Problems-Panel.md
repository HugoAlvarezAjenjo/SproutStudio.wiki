# Problems Panel

![A syntax error in the editor, the preview and the Problems panel](images/workspace-problems-panel.png)

The Problems panel at the bottom of the editor lists every error PlantUML finds: across all the diagram
blocks in the file, and every bad line within a block, not just the first one PlantUML stops at. The
same lines are marked in red in the editor.

- Open it with ⌘6 (Ctrl+6), View → Show Problems, or by clicking the problem count in the status bar.
- Each row shows the message and where it is: "Diagram 2 · line 7", or just "line 7" in a file with one
  diagram.
- Clicking a row jumps to that line and switches the preview to that diagram.
- The header always shows "No problems" or the error count. The list stays collapsed until you open it,
  and remembers whether it was open.
