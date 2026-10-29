# Architecture

MVVM in layers. **Arrows point down only.** `ArchitectureTest` fails the build if one points up.

![The layers](images/layers.png)

Source: [`diagrams/layers.puml`](diagrams/layers.puml). The repo has the detailed versions in
`docs/architecture.puml` (layers, ownership, typing flow) and `docs/dependencies.puml` (main classes,
drawn by hand: update it when you move things).

## Where does my code go?

| It… | Put it in | Example |
|---|---|---|
| Understands PlantUML text, with no UI and no IO | `domain/` | Outline, completion, rename, folding |
| Reads or writes files, runs PlantUML or Git | `services/` | `RenderService`, `GitRepository`, `DocumentStore` |
| Differs per operating system | `platform/` | Trash, Finder, terminal, `SingleInstance` |
| Is a screen or panel | `features/<name>/` | `features/outline/` |
| Is reused by several screens | `ui/designsystem/` | menus, `Action`, theme |
| Is tiny plumbing for everyone | `core/` | dispatchers, settings store, `Os` |
| Wires it all together | `app/` | `AppGraph`, `WindowManager` |

## The layers

| Layer | May use | Must not |
|---|---|---|
| `app` | everything | — |
| `features` | `ui/designsystem`, `platform`, `services`, `domain`, `core` | reach up to `app`, read `AppGraph.default` |
| `ui/designsystem`, `platform` | `core` | know any feature |
| `services` | `domain`, `core` | touch the UI |
| `domain` | `core` | Compose, coroutines, Swing, JGit, IO * |
| `core` | nothing in the app | — |

\* A few value types (`TextRange`, `TextFieldValue`) and JGit's diff algorithm are allowed.

## A feature folder

```
features/outline/
  OutlinePanel.kt   ← draws. Gets state and callbacks, not the whole ViewModel
  OutlineRows.kt    ← pure: tree → rows. Tested without UI
  OutlineIcons.kt   ← icon per kind
```

The logic it shows lives in `domain/plantuml/Outline.kt`.

## Folders

```
src/main/kotlin/es/hugoalvarezajenjo/sproutstudio/
  app/              main(), AppGraph, WindowManager, RunningInstance
  core/             buildinfo · concurrency · i18n · os · settings · text · viewmodel
  domain/           editing · git · plantuml · session · text
  services/         files · git · persistence · render
  platform/         Platform + MacPlatform / WindowsPlatform / LinuxPlatform on AwtPlatform
  features/         document · editor · explorer · git · outline · palette · preview
                    problems · quickpreview · search · settings · templates · workspace
  ui/designsystem/  theme, menus, actions, shared components
src/main/composeResources/
  values/           English strings
  values-es/        Spanish strings
src/test/           same layout as main
samples/            example diagrams
.github/workflows/  ci.yml (tests) · release.yml (tag → release)
```

## Key pieces

| Piece | Role |
|---|---|
| `AppGraph` | Builds every object by hand. No DI framework |
| `WindowManager` | The list of open windows. `main()` draws one per entry |
| `WorkspaceViewModel` | One project window: tabs, panels, layout |
| `WorkspaceActions` | Each editor action defined once, used by menu bar, palette and editor menu |
| `RenderService` | PlantUML in-process. One queued worker, offline guard |
| `DocumentStore` | The only writer of diagram files |
| `Platform` | Everything OS-specific. Tests use a fake |

Next: [Code Conventions](Dev-Conventions).
