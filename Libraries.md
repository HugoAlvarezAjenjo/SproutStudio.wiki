# Libraries: C4, AWS and Azure

Bundled with the app. No download, no network.

```plantuml
!include <C4/C4_Container>
!include <awslib14/AWSCommon>        ' AWS: this first…
!include <awslib14/Compute/Lambda>   ' …then the icons you use
!include <azure/AzureCommon>         ' Azure: same idea
!include <azure/Compute/AzureFunction>
```

| Library | Include | Licence |
|---|---|---|
| C4 | `<C4/C4_Context>` · `C4_Container` · `C4_Component` · `C4_Dynamic` · `C4_Deployment` · `C4_Sequence` | MIT |
| AWS | `<awslib14/AWSCommon>` + icons | See [its repo](https://github.com/awslabs/aws-icons-for-plantuml) |
| Azure | `<azure/AzureCommon>` + icons | MIT |
| More | gcp · kubernetes · tupadr3 · office · material… | Each its own |

- Typing `!include <` suggests the paths.
- [Templates](Templates) has ready-made C4, AWS and Azure diagrams.

## Your own files

| Write | Includes |
|---|---|
| `!include common/style.iuml` | A file relative to the diagram |
| `!include https://…`, `!includeurl` | ✗ Refused: the app never goes online |

- Completion suggests local folders and files.
- [Go to Declaration](Navigation-and-Refactoring) follows them.
- Examples: the `samples/` folder in the repository.
