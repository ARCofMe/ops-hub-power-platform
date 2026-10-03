# BlueFolder to Dataverse Mapping — Draft

This is a planning schema, not a finalized Dataverse implementation. Logical names and field types must be confirmed during solution creation.

| BlueFolder concept | Proposed Dataverse table | Ownership |
|---|---|---|
| User / technician | Ops User Mapping | BlueFolder identity + Entra mapping |
| Customer | Customer Cache | BlueFolder |
| Customer location | Service Location Cache | BlueFolder |
| Equipment | Equipment Cache | BlueFolder |
| Service request | Service Request Cache | BlueFolder |
| Assignment / appointment | Assignment Cache | BlueFolder |
| SR status | Service Request Cache + Status Mapping | BlueFolder raw; Ops normalized category |
| Comment / technician note | Service Note | boundary TBD by note type |
| Attachment / photo | Service Photo / metadata | boundary TBD after attachment POC |
| Labor | Labor / Closeout staging | BlueFolder final record |
| Material | Material Cache / Parts workflow linkage | BlueFolder final record |
| Attention item | Attention Item | Dataverse |
| Parts case | Parts Case | Dataverse |
| Parts request | Parts Request | Dataverse |
| Workflow/policy history | Workflow Event | Dataverse |
| Sync state | Integration Sync State | Dataverse |

## Every cached BlueFolder record should include

- BlueFolder source ID
- last successful source refresh time
- source last-modified value when BlueFolder exposes a reliable one
- synchronization status/error fields where useful
- raw source status/value when normalization is applied

## Status handling

Do not replace tenant-specific BlueFolder status strings with invented Power Platform statuses. Preserve the raw BlueFolder value and separately map it to coarse Ops Hub categories used for routing and UI behavior.

## Identity mapping

A dedicated mapping is required between Microsoft/Entra identity and BlueFolder user ID. Discord identity is not required for the Power Platform core and should not be carried forward as a primary identity dependency.
