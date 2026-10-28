# Roadmap

What is planned. Released changes are in the
[changelog](https://github.com/HugoAlvarezAjenjo/SproutStudio/blob/main/CHANGELOG.md).

## 1.4.0

- **Single instance on Windows and Linux:** double-clicking a `.puml` opens it in the window that is
  already running instead of starting another process.
- **Outline panel:** the participants, classes and packages of the file, click to jump.

## Later

- Command-line export: `sproutstudio --export docs/ --format svg`.
- A CI step that installs and launches the built `.dmg`, `.msi` and `.deb` before publishing.
- Maybe: click a class in the preview to jump to its line. PlantUML only marks the source line for
  class, component, state and use case diagrams, so sequence and activity diagrams would need guessing.
