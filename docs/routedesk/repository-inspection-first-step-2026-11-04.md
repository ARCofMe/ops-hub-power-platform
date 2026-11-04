# RouteDesk repository inspection and first build step — 2026-11-04

## Inspected sources
- `README.md`: already calls for RouteDesk model-driven first with custom pages; its statement that BlueFolder remains the long-term source of truth is **stale**. See `docs/architecture.md` and `docs/fielddesk-checkpoint-2026-10-31.md` for the superseding migration goal.
- `docs/architecture.md`: Dataverse is the intended canonical operational platform; BlueFolder temporary projection/migration.
- `solutions/ARCOMOPSHUB/solution.xml`: **unmanaged 1.0.0.2**, publisher prefix `arcom`; root tables `arcom_assignment`, `arcom_jobphoto`, `arcom_partdisposition`, `arcom_partrequest`, `arcom_servicematerial`, `arcom_servicerequest`, `arcom_technician`, `arcom_techniciannote`, plus systemuser, photo choice, one flow, FieldDesk Canvas app and BlueFolder connector. **No RouteDesk model-driven app component in this snapshot.**
- `solutions/ARCOMOPSHUB/README-source-snapshot.md`: partial sanitized snapshot, **not importable**, and old flow has a nonfunctional technician-ID placeholder.
- `docs/fielddesk/data-contract.md`: additional live-reported Part Request Lines and Visits contracts absent from 1.0.0.2 manifest; later tenant changes not exported.
- `docs/fielddesk-checkpoint-2026-10-31.md`: Assignments own scheduled times; Visits own actual times; avoid duplicating timestamps.
- `docs/routedesk/foundation-architecture-2026-11-04.md`: proposed queue-first model-driven app with custom pages.

## Findings / limits

Repo inspection **cannot verify current live tenant tables, fields, relationships, model-driven apps, permissions or deployment**. Current tenant may contain many more PartsDesk/FieldDesk entities. Do not create duplicate tables based on the old manifest. Existing `Assignments` has appointment start/end; whether separate Appointment table is required is undecided. Keep initial app inside existing unmanaged `ARCOM OPS HUB` solution unless environment strategy calls for a separate solution.

## First implementation step — safe shell

In the correct **development** environment:
1. Open make.powerapps.com → Solutions → `ARCOM OPS HUB`.
2. Review existing tables and app list. Verify Service Requests, Assignments and any existing RouteDesk app. Capture their display names, logical names, and relationships; don't edit tables yet.
3. If no RouteDesk exists, choose **New → App → Model-driven app** within the solution; name **RouteDesk**. Create a minimal navigation group **Office** with existing **Service Requests** and **Assignments** tables, then save/publish. If app creation menu differs, use the current maker UI and keep app solution-aware.
4. Smoke test: open app, confirm Service Requests and Assignments list views load and a record opens. Check security with a non-admin test role before treating app as ready.
5. Record exact live tables, screenshots, app ID and test outcome in a follow-up checkpoint. Do not create a custom page or new queue table yet.

**Why:** proves model-driven app/solution wiring and data reuse before creating custom UI or schema. The first *functional* vertical slice will be an Action Queue over existing SR/assignment data, with a dedicated task/blocker model only after schema inspection.

## Next after shell

Design and validate Action Queue: work item owner, type, related SR/assignment, priority, due date, blocker, state, next action, source event/deduplication. Build a minimal model-driven view, then a custom page only where it materially improves dispatcher UX. Validate transition from triage to ready-to-schedule on test records, including no-blocker rule.
