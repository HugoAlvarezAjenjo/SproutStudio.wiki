# Code Conventions

## Enforced by tests

Break one and `./gradlew test` fails.

| Rule | Checked by |
|---|---|
| Layers only depend downwards ([Architecture](Dev-Architecture)) | `ArchitectureTest` |
| Every file sits in a layer | `ArchitectureTest` |
| One public class per file, named like the file | `ArchitectureTest` |
| One public screen Composable per file, named like the file | `ArchitectureTest` |
| OS differences only in `platform/` (no `ProcessBuilder`, `Os.family`… elsewhere) | `ArchitectureTest` |
| Only `main()` reads `AppGraph.default` | `ArchitectureTest` |
| No `stringResource` directly: use `tr(...)` / `text(...)` | `ArchitectureTest` |
| Every string exists in English and Spanish | `TranslationsTest` |

## Texts

| Where you are | Use | Why |
|---|---|---|
| Inside a Composable | `tr(Res.string.x)` | Repaints when the language changes |
| Anywhere else (menus, palette, errors) | `text(Res.string.x)` | Plain function, reads the current language |
| A shortcut label | `shortcutHint("F7", alt = true, command = false)` | ⌥F7 on macOS, Alt+F7 elsewhere |

New string → add it to **both** `values/strings.xml` and `values-es/strings.xml`.

## Writing code

- **One responsibility per file.** New logic gets its own file, not a bigger `CodeEditor`.
- **Pure first.** Calculations go in plain functions or `domain/`, with tests. Views only connect pieces.
- **Reuse, don't copy.** Look for an existing helper before writing one.
  An action used in several menus → define it once in `WorkspaceActions`.
- **Imports, not full names** (`File`, not `java.io.File`).
- **ViewModels** change state on Main only. No `Snapshot.withMutableSnapshot`: keep fields that change
  together in one state value.
- **Refactor as you go.** Found duplication while adding a feature? Fix it in a separate commit first.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/):

```
feat(outline): Add an Outline panel with the file's symbols
fix(editor): Scroll while dragging a selection past the edge
refactor(git): Split the stash popup out of CommitPanel
test: Wait for git popup buttons to be enabled
docs: Update CHANGELOG
```

- Capitalised subject, imperative, no full stop, ≤ 50 characters.
- A refactor and the feature that needed it → two commits.
- A fix unrelated to the branch → its own commit or branch.
- History on `main` stays linear: merge with `--ff-only`.

Next: [Testing](Dev-Testing).
