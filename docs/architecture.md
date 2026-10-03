# Architecture

## System ownership

### BlueFolder owns
Customers, customer locations, equipment, service requests, assignments/appointments, native SR status, BlueFolder comments, labor, materials, attachments, and BlueFolder users.

### Dataverse owns
Ops Hub workflow state that BlueFolder does not model cleanly: attention ownership/state, parts case/request workflow state, app-level synchronization metadata, normalized status/category values, policy/exception state, and other cross-role coordination records.

Dataverse may cache selected BlueFolder data for app performance and offline/low-connectivity use. Cached fields must retain the BlueFolder identifiers needed for reconciliation.

## Integration direction

Initial design:

```text
BlueFolder API
      |
      v
Integration boundary
(custom connector / flow / supporting service where justified)
      |
      v
Dataverse cache + workflow state
      |
      +--> FieldDesk
      +--> RouteDesk
      +--> PartsDesk
```

Do not assume a custom connector alone is the final sync architecture. BlueFolder's XML API, authentication, attachment behavior, rate/error handling, and required synchronization patterns must be validated during the proof of concept.

## Existing assets worth preserving

The existing unofficial Python BlueFolder SDK already documents/implements coverage for assignments, appointments, service requests, customers/locations, equipment, labor, materials, attachments, comments, users, and other domains. It is a reference for API semantics and edge cases even if Power Platform ultimately talks to BlueFolder through a different integration boundary.

The existing Ops Hub backend also contains normalized BlueFolder status semantics and workflow rules. Those rules should be cataloged before replacing the backend.

## App strategy

### FieldDesk
Canvas app optimized for phone/tablet and technician task flow. Offline behavior is a design requirement to evaluate early.

### RouteDesk
Start model-driven because dispatch work is data-dense and benefits from Dataverse views/forms/security. Use custom pages where a board, route, or other purpose-built interaction is materially better.

### PartsDesk
Start model-driven for case/request lifecycle and ownership. Add custom pages only where they simplify actual parts work.

## Identity

Power Platform / Microsoft Entra identity becomes the app identity. BlueFolder user IDs remain integration identities and require an explicit mapping table. Do not encode technician/dispatcher identity into application builds.

## Environment strategy

Expected lifecycle:

- Developer environment: individual build/test
- Test environment: integration/UAT
- Production environment: operational deployment

Environment variables and connection references must be solution-aware. Secrets stay outside source control.

## Key risks to prove early

1. BlueFolder authentication and XML request/response handling from the chosen Power Platform integration path.
2. BlueFolder API throttling/error behavior under synchronization.
3. Attachment/photo upload and storage behavior.
4. Offline FieldDesk behavior and conflict/retry handling.
5. Mapping Microsoft/Entra users to BlueFolder users.
6. Clear source-of-truth rules to prevent Dataverse/BlueFolder update loops.
7. Premium licensing impact of Dataverse/custom connectors for production users.
