# Libraries: C4, AWS and Azure

PlantUML's standard library is part of the PlantUML jar bundled with the app, so these includes work
with no download and no network:

```plantuml
!include <C4/C4_Container>            ' C4_Context, C4_Component, C4_Dynamic, C4_Deployment, C4_Sequence
!include <awslib14/AWSCommon>         ' AWS: include this first, then the icons you use
!include <awslib14/Compute/Lambda>
!include <azure/AzureCommon>          ' Azure: same idea
!include <azure/Compute/AzureFunction>
```

Typing `!include <` suggests the paths: the C4 levels, the common AWS and Azure icons, and every other
library in the stdlib (gcp, kubernetes, tupadr3, office, material…), which all work the same way.

The [templates](Templates) include ready-made C4 Context, C4 Container, AWS and Azure diagrams to start
from.

## Your own includes

`!include common/style.iuml` includes a file relative to the diagram. Completion suggests local folders
and files, and [Go to Declaration](Navigation-and-Refactoring) follows them. The `samples/` folder in the
repository shows includes, functions, procedures and variables in action.

Remote includes (`!include https://…`, `!includeurl`) are refused, because the app never goes online.
See the [FAQ](FAQ).

## Licences

The icon sets keep their own licences: C4-PlantUML and Azure-PlantUML are MIT; for
aws-icons-for-plantuml, see its repository.
