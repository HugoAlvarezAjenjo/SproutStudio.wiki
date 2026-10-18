# Roadmap

What is planned. Released changes are in the
[changelog](https://github.com/HugoAlvarezAjenjo/SproutStudio/blob/main/CHANGELOG.md).

## 1.3.0

- **Theme selector:** more than Dark and Light.
- **Linux:** `.deb` and a portable `.tar.gz`, with CI on Ubuntu.
- **Click the diagram to jump to the code:** click a class or an arrow in the preview and the caret goes
  to its line. Feasibility depends on the diagram type.
- **Single instance on Windows and Linux:** double-clicking a `.puml` opens it in the window that is
  already running instead of starting another process.

## Later

- Outline panel: the participants, classes and packages of the file, click to jump.
- Soft wrap for long notes and texts.
- Command-line export: `sproutstudio --export docs/ --format svg`.
- A CI step that installs and launches the built `.dmg` and `.msi` before publishing.
