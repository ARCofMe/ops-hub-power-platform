# RouteDesk — morning build plan: BlueFolder intake and parts activity sync (2026-11-04)

## Current checkpoint (verified in Power Apps UI)

- RouteDesk model-driven app has Service Requests and Assignments navigation.
- Service Request main form `RouteDesk - Service Request` displays customer/location, equipment/complaint, and Office & Integration details. Initial form-selection issue resolved; published runtime shows the intended form.
- `RouteDesk - Dispatch Queue` view shows Service Request Number, Customer Name, Service Address, Appliance Type, Complaint, BlueFolder Status, Dispatch Stage.
- `Dispatch Stage` choice: Needs Triage (151650000), Awaiting Readiness (151650001), Ready to Schedule (151650002), Scheduling in Progress (151650003), Scheduled (151650004), Reschedule Required (151650005), Dispatch Complete (151650006).
- `RouteDesk - Needs Triage` view filters Status=Active AND Dispatch Stage=Needs Triage. Verified: test SR **103476** appears after manually assigning Needs Triage. BlueFolder status for that record was Scheduled; this is a **test-only deliberate inconsistency**, not a production mapping. Restore or reconcile this test stage before operational use.
- `RouteDesk - Awaiting Readiness` was proposed but not confirmed built.

## Operating decision / safety boundary

**BlueFolder stays authoritative and operational through development and preproduction.** RouteDesk consumes BlueFolder service requests and activity for development/testing. Initial flows are **read-only against BlueFolder** and **write only to Dataverse**. Do not modify BlueFolder status, notes, assignments, appointment dates, or order data. Do not assume BlueFolder notes are accessible until API operations are inspected. Existing import already populated real records; **inspect and extend/reuse it instead of creating a duplicate writer**.

## Flow A — incremental BlueFolder service request intake (first priority)

**Suggested name:** `RouteDesk - Sync BlueFolder Service Requests`

**Morning creation steps**
1. In Power Automate > Solutions, locate the **existing BlueFolder Service Request import/sync** flow and child flows; inspect trigger, recurrence, connector operations, pagination, ID mapping, Dataverse upsert, error handling. Save a copy only if needed; avoid simultaneous duplicate writers.
2. Identify supported BlueFolder API listing/filter operations for **new/unassigned** service requests and the exact meaning of “unassigned” (no technician assignment? no scheduled appointment? both?). Validate whether a modified-since filter exists. Do not guess endpoint names.
3. Start with a **manual trigger** and a narrow date/sample window; later add a scheduled recurrence (e.g. 15 minutes, configurable). Keep an overlap/lookback window to catch late edits.
4. Retrieve eligible BlueFolder SRs; handle paging, throttling, transient failures. Capture ID, status, modified timestamp, customer/address, equipment, complaint, assignment/schedule facts as available.
5. Match Dataverse SR by **BlueFolder Service Request ID** (not customer/name or display number alone); create if missing, update mapped BlueFolder-owned fields if present. Ensure unique key/upsert or a robust duplicate guard. Preserve RouteDesk-owned Dispatch Stage and manual triage/blocker data on refresh.
6. New-record stage default only after mapping rules are verified. Suggested candidate: Needs Triage for genuinely unassigned/new cases; existing Scheduled jobs must not be forced into Needs Triage. Do not auto-transition stages for existing rows.
7. Log run counts (read/created/updated/skipped/errors), source IDs and sync watermark. Advance watermark only after successful processing; provide retry/reconciliation path.

**Acceptance:** existing SR does not duplicate after two runs; a new test SR imports once; source edits refresh mapped fields; manual Dispatch Stage remains unchanged; scheduled/assigned records are not misclassified; failed run is diagnosable.

## Flow B — BlueFolder parts-order and recent-notes activity import (second priority)

**Suggested name:** `RouteDesk - Sync BlueFolder Parts Activity`

**Scope clarification:** This plan is **BlueFolder -> Dataverse**. If the actual intent is **PartsDesk notes -> BlueFolder**, that is a separate, potentially production-impacting write-back flow and must not be enabled without explicit approval and verified API permissions.

**Morning creation steps**
1. Inspect the BlueFolder connector/wrapper for service request **comments/notes, materials, item lists, order-related fields and audit logs**. Confirm which operation actually exposes a parts-ordered event, author, timestamp and unique event ID. **Do not equate any new note with parts ordered**.
2. Start with manual trigger and a single known SR containing parts-order activity; retrieve recent activity from BlueFolder. Test API responses before designing parsing.
3. Store source activity in an existing suitable Dataverse table if one exists; otherwise design a minimal `BlueFolder Service Activity` table: Source Event ID (unique), BlueFolder SR ID / SR lookup, Activity Type, Original Note/Text, Author, Occurred At, Imported At, Source, and raw source payload/reference where appropriate. Check existing schema first.
4. Upsert activity idempotently using source event ID (or a carefully defined composite fingerprint only if IDs unavailable); never overwrite technician-authored notes in Dataverse.
5. Show latest relevant activity in RouteDesk and PartsDesk via related view/timeline, preserving source, author and time. Do not overwrite the complaint or service-request summary with notes.
6. Represent **ordered**, **received**, **staged**, and **all required parts ready** separately. Do not infer parts readiness solely from free-text notes; no automatic Ready to Schedule without verified absence of blockers.
7. After single-SR test, run a limited historical backfill, then add scheduled incremental sync and logging/watermarks.

**Acceptance:** new source note appears once with original content/author/time, repeat sync adds no duplicates, unrelated notes do not trigger readiness, parts ordered does not mark ready, and BlueFolder remains unchanged.

## Shared prerequisites / next questions

- Find the current successful BlueFolder SR import flow name and its trigger/actions.
- Confirm the exact API operations and credentials for listing **unassigned** SRs and fetching **notes/parts activity**.
- Confirm whether “update calls that parts were ordered on so they have recent notes” means *import BlueFolder notes to RouteDesk* or *push PartsDesk notes to BlueFolder*. **No write-back until resolved**.
- Verify Dataverse `BlueFolder Service Request ID` uniqueness and SR/assignment relationship before adding a second sync.
- Keep the production BlueFolder workflow untouched. Document flow definitions and actual tests in repo after implementation; tenant flows are not modified by this documentation commit.

## Suggested morning sequence

**First 15 min:** inspect existing import and API operations. **Next 30–45 min:** adapt/test incremental SR sync. **Then:** inspect notes endpoint and test one known parts-order SR. Build notes sync only after confirming the available source data.

Related: [Roadmap](../roadmap.md), [BlueFolder mapping](../bluefolder-mapping.md), [Triage/parts handoff](triage-parts-dispatch-discovery-2026-10-14.md).
