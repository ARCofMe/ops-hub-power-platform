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
    +--> RouteDesk   (Model-driven first; custom pages where useful)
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

## Latest RouteDesk implementation checkpoint

The [November 7 Route Planner Studio checkpoint](docs/routedesk/route-planner-checkpoint-2026-11-07.md) records a working four-tab canvas prototype and a live Dataverse backlog gallery. Territory/zone/technician coverage, draft routes, readiness filters, capacity, and customer tentative scheduling remain planned. The Studio screen has **not** yet been exported into the repository; documentation is not a deployable app snapshot.
