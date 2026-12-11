# ARCoM Ops Hub — Power Platform

Power Platform implementation of the ARCoM Ops Hub ecosystem.

## Goal

Rebuild the proven Ops Hub workflows on Microsoft Power Platform without blindly porting the existing UI or technical debt.

BlueFolder remains the operational system of record during development and migration. Dataverse/OpsHub is the intended future canonical platform, subject to verified migration and reconciliation; role-focused Power Apps support technicians, dispatch/service management, and parts operations.

## Target architecture

```text
BlueFolder
    |
    v
BlueFolder integration / custom connector
    |
    v
Dataverse
    |
    +--> FieldDesk   (Canvas app; mobile/tablet)
    +--> RouteDesk   (Canvas-first dispatch UX; model-driven admin views optional)
    +--> PartsDesk   (Model-driven first; custom pages where useful)
    |
    +--> Power Automate (sync, notifications, workflow automation)
```

## Source systems reviewed

This rebuild is informed by the current ARCoM repositories:

- `ARCofMe/ops-hub`
- `ARCofMe/field-desk`
- `ARCofMe/route-desk`
- `ARCofMe/parts-desk`
- `ARCofMe/bluefolder-api`

Those repositories remain reference implementations. This repository is the authoritative home for the Power Platform implementation.

## Product boundaries

### FieldDesk
Technician execution surface:
Today -> active stop -> job -> notes/photos -> parts/exception handoff -> closeout.

### RouteDesk
Dispatch/service-management surface:
Board, triage, attention, service-request workspace, routes, and intake.

### PartsDesk
Parts operations surface:
Board, cases, requests, ownership, ordering/ETA/tracking/receipt/readiness, and dispatch handoff.

### Ops Hub
Shared workflow/data model rather than another busy operator UI. Dataverse and automation should carry shared state and business rules.

## Development principles

1. Preserve proven workflows and business rules, not legacy screen layouts.
2. Keep BlueFolder authoritative for its operational data until a verified migration and cutover; avoid unapproved production write-back.
3. Do not make every screen wait on a live BlueFolder API call.
4. Keep role-specific apps focused and simple.
5. Put shared workflow state in Dataverse instead of duplicating it across apps.
6. Use solutions and source control from the beginning.
7. Never commit credentials, API keys, environment-specific connection secrets, or exported production data.
8. Build a thin vertical slice before broad feature parity.

## First milestone

Prove the full path:

```text
BlueFolder -> integration -> Dataverse -> FieldDesk Today -> Job Detail
```

The first milestone is read-focused. Mutation workflows (notes, photos, parts, closeout) follow after identity, mapping, sync, and ownership boundaries are proven.

## Repository layout

- `docs/` architecture, workflow, mappings, setup, and decisions
- `solutions/` unpacked Power Platform solution source
- `connectors/` BlueFolder connector/integration source
- `dataverse/` schema and mapping documentation
- `power-automate/` flow documentation/source as applicable
- `tests/` integration fixtures and verification notes

See `docs/development-setup.md` for the starting workflow.

**Dispatch Board Canvas (December 4, 2026):** [Studio checkpoint and Dispatch Queue handoff](docs/routedesk/dispatch-board-canvas-checkpoint-2026-12-04.md) documents the currently working UI, reusable TopBar/menu/sidebar changes, tested interactions, and unexported-source caveat.

**Current export (December 10, 2026):** [ARCOM Ops Hub 1.0.0.14 source snapshot](solutions/ARCOMOPSHUB-1.0.0.14/README.md) contains the exported FieldDesk and RouteDesk Canvas source, packaged flow definitions, and PartsDesk metadata inventory.

## Latest RouteDesk implementation checkpoint

The [November 7 Route Planner Studio checkpoint](docs/routedesk/route-planner-checkpoint-2026-11-07.md) records the original working four-tab Canvas prototype and Dataverse backlog. Newer **checked-in screen-source artifacts** include [Dispatch Queue](docs/routedesk/ui/navigation/DispatchQueueScreen.pa.yaml), [Route Planning](docs/routedesk/ui/navigation/RoutePlanningScreen.pa.yaml), [Dispatch Board](docs/routedesk/ui/dispatch-board/DispatchBoardScreen.pa.yaml), territory/zone editing and a shared navigation component. Planner source now contains single-technician draft/publish Assignment logic; the board reads saved Assignments and Visits. A source artifact is **not proof of current Studio deployment, complete tenant export, or production-safe publish**.

The [November 20 dispatch/admin reconciliation](docs/routedesk/dispatch-admin-reconciliation-2026-11-20.md) cross-references stakeholder needs to actual files, records gaps and tests, and introduces a **transitional, BlueFolder-only waiting-parts queue filter**. Shared readiness, concurrent booking safety, skill/ZIP locks, multi-tech scheduling, map optimization, native/email intake, and communications remain unfinished. See the [central roadmap](docs/roadmap.md) for development order.



The [November 30 RouteDesk Canvas dashboard checkpoint](docs/routedesk/dashboard-canvas-checkpoint-2026-11-30.md) documents the Power Apps Studio-built dashboard components, visually confirmed layout, placeholder data, known KPI click-overlay issue, and next live-data integration steps. It is a conversation/screenshot checkpoint, **not** a fresh exported source snapshot or a verified Dataverse integration.

## November 9 RouteDesk planning packet

The [November 9 territory/routing/retailer discovery checkpoint](docs/routedesk/discovery-checkpoint-2026-11-09.md) records field-validated operational requirements and unresolved questions. A separate [Canvas build starter](docs/routedesk/canvas-build-starter-2026-11-09.md) provides **synthetic demo Power Fx**, a minimal **unverified** clipboard YAML example, and links to three dark-mode SVG layout concepts (dispatch board, territory coverage, retailer deadline risk).

This is **design documentation only**. It does not supersede the actual November 7 Studio implementation checkpoint or imply the new screens, Dataverse tables or map controls have been deployed. Capture a fresh Studio solution export before claiming source parity.
