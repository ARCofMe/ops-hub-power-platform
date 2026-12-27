# Power Automate Flow Catalog

## 1.0.0.19 development export

See the [1.0.0.19 export inventory](../solutions/ARCOMOPSHUB-1.0.0.19/README.md) for the newer package's workflow and table list. Use it to confirm component presence. Live enablement, wiring, and runtime behavior still need separate verification.

_Last updated: 2026-11-25 (solution export 1.0.0.12)_

This catalog is the human-readable tree view for OpsHub ecosystem flows. The live Power Platform tenant remains authoritative until a fresh solution export is unpacked and compared. Do not rename, enable, disable, delete, or replace a live flow solely from this document.

## Naming convention

| Prefix | Meaning |
|---|---|
| `INT-BF-ORCH` | BlueFolder integration parent/orchestrator |
| `INT-BF-CHILD` | Reusable BlueFolder integration child |
| `PD-ACTION` | PartsDesk user-triggered action |
| `PD-AUTO` | PartsDesk background automation |
| `RD-ACTION` / `RD-AUTO` | RouteDesk action / automation |
| `FD-ACTION` / `FD-AUTO` | FieldDesk action / automation |

Use plain-language outcomes after the prefix. Names below marked **Proposed** are target names, not claims about live tenant names.

## Status legend

- **Exported snapshot** — definition exists in the checked-in solution snapshot, which may be behind the tenant.
- **Verified in tenant** — behavior was observed in a controlled tenant test and documented.
- **Observed/configured** — reported configured in Studio/designer but not fully tested or freshly exported.
- **Planned** — design direction only.
- **Verify in tenant** — exact current name, definition, enabled state, or dependencies must be inspected.
- **Replacement in progress** — preserve the existing flow until the replacement passes acceptance tests.
- **Legacy candidate** — do not delete until callers, run history, and replacement coverage are verified.

## Current inventory

| Current / proposed name | Domain and kind | Trigger | One promised outcome | Reads | Writes | Calls / called by | Evidence and current status |
|---|---|---|---|---|---|---|---|
| **BlueFolder - Manual Sync Test** | Integration; current mixed-responsibility test flow | Manual; exact current trigger to verify | Retrieve a technician/day assignment set and synchronize related Dataverse data | BlueFolder assignments and materials; Dataverse existing rows | Dataverse Assignments, Service Requests, Service Materials; exact current set to verify | Exported definition uses BlueFolder connector; live callers unknown | **Exported snapshot / verify in tenant.** Checked-in workflow: `solutions/ARCOMOPSHUB/Workflows/BlueFolder-ManualSyncTest-EFBCC06F-F4BF-F111-AAAF-00224802911B.json`. Sanitized source has a nonfunctional technician-ID placeholder and is not deployable unchanged. Existing definition manually implements find/update-or-add behavior. |
| **INT-BF-ORCH – Refresh Assignment Date Range** | Integration orchestrator | Proposed manual date range initially; scheduled later | For each eligible technician and date, call the technician-day child and summarize success/failure | Active technicians; requested dates | Sync run/log only; no entity-specific mapping logic | Calls `INT-BF-CHILD – Sync Technician Day` | **Planned.** Exact live weekly/multi-day candidate must be identified among similarly named flows before building. |
| **INT-BF-CHILD – Sync Technician Day** | Integration child | Called with technician ID and service date | Retrieve one technician/day and process every returned assignment | BlueFolder assignment endpoint | Delegates entity writes to upsert children; returns counts/errors | Called by date-range orchestrator; calls assignment/SR/material children | **Replacement in progress / verify in tenant.** A technician/day child was successfully exercised previously, but exact live name, response contract, connections, and current callers must be cataloged from designer/run history. |
| **INT-BF-CHILD – Upsert Service Request** | Integration child | Called with normalized BlueFolder SR payload | Create or update exactly one Dataverse Service Request by stable source key | Dataverse Service Requests | One Dataverse Service Request | Called by technician-day child | **Planned.** First verify an alternate key or other unique constraint for Source System + BlueFolder Service Request ID. |
| **INT-BF-Upsert Assignment** (exported name; prior notes: INT-BF-CHILD - Upsert Assignment) | BlueFolder integration child | Manual/child-flow trigger with six text inputs (BF assignment ID, Eastern-local start/end, BF tech ID, BF SR ID, appointment window) | Create or update one BlueFolder-keyed Dataverse Assignment while preserving native fields and rejecting invalid references | Dataverse Assignments, Technicians, Service Requests | Dataverse Assignment: create or selected BlueFolder-owned field updates | Verified caller: `INT-BF-TEST - Call Upsert Assignment`; actual BF sync parent not yet connected | **Verified in tenant (2026-11-24 ET) and present in 1.0.0.11 export.** Sequential create/repeat update, AM→PM, valid technician reassignment, invalid tech/SR rejection and parent-child response passed. Active BF Assignment ID alternate key observed; not atomic. [Detailed checkpoint](bluefolder-assignment-upsert-checkpoint-2026-11-24.md). |
| **INT-BF-TEST - Call Upsert Assignment** | Integration regression-test parent | Manual trigger | Call the tested assignment child with fixed synthetic inputs and report success | Child-flow response | Child performs target write; parent none directly | Calls `INT-BF-CHILD - Upsert Assignment` | **Verified in tenant and present in 1.0.0.11 export.** Received `Succeeded` and `TEST-INTBF-ASG-001` from child. Retain for regression testing. |
| **INT-BF - Sync Tech Assignments** | BlueFolder integration parent | Proposed: manual BF Technician ID and target date | Retrieve real BlueFolder technician/day assignments, normalize them, ensure linked SRs exist, and call the assignment child | BlueFolder ListAssignments and Dataverse SR existence | Delegate Dataverse Assignment changes to tested child | Calls `INT-BF-CHILD - Upsert Assignment`; planned only | **Planned / not verified created.** Next integration slice; inspect actual BF payload before mapping times or fanning out. |
| **RD-CHILD - Assess SR Readiness** | RouteDesk read-only decision child | **Proposed:** manual/child flow with Dataverse Service Request GUID | Return v0 eligibility + blocker reasons for one SR, without updating it | Service Requests, Readiness Blockers | No table writes; response only | Future app action wrapper + authoritative scheduling service | **Planned after 1.0.0.12 source audit.** Do not claim implemented; [shared-decision contract and exact rule inventory](routedesk/readiness-centralization-audit-2026-11-25.md). |
| **RD-AUTO-Tomorrow's Dispatch Review** | RouteDesk read-only dispatch exception review | **Manual Button** in 1.0.0.12 export; not yet scheduled | Compose a report for target day with missing service address, explicit readiness blockers, missing technician or route start/end, and empty-schedule warnings | Dataverse Assignments, linked SRs, Technicians, Technician Route Days, Readiness Blockers | Compose summaries in run history; **no Teams/email action** | Standalone, no calls to assignment child | **Verified in tenant test paths, exported in 1.0.0.12.** Earlier run reports reviewed 16–20 assignments. Critical local-date bug: `addDays(utcNow(),1,'yyyy-MM-dd')` selects tomorrow in UTC, not Eastern. Paginated reads, broad readiness and historical timestamp backfill remain unverified; [source audit](solution-export-baseline-2026-11-25-v1.0.0.12.md). |
| **INT-BF-CHILD – Sync Service Materials** | Integration child | Called with BlueFolder service-request ID / normalized materials | Upsert every returned material without duplicates | BlueFolder materials; Dataverse Service Materials | Dataverse Service Materials | Called by technician-day or SR child; exact boundary to decide | **Existing behavior verified historically; target split planned.** Repository records a second sync produced no duplicate material rows. Exact live action placement and flow name require inspection. |
| **RouteDesk - Sync BlueFolder Service Requests** | RouteDesk/integration boundary | Proposed manual sample, later configurable recurrence | Import eligible BlueFolder service requests read-only into Dataverse | BlueFolder SR data; Dataverse mappings | Dataverse projection/cache tables | Should reuse shared integration children rather than become a duplicate writer | **Suggested/planned name only.** Documented in `docs/routedesk/bluefolder-sync-morning-plan-2026-11-04.md`; do not assume it exists. No BlueFolder write-back. |
| **PartsDesk - Process Part Disposition** | PartsDesk background automation | Dataverse Part Disposition modification | Process a supported FieldDesk disposition against the correct allocation without duplicate consumption | Part Dispositions, request lines, stock allocations/lots | Stock allocation state and related audit data | Triggered by FieldDesk disposition changes | **Verified controlled tenant test; not production-ready.** Flow was documented Off during development. Supports a constrained exactly-one allocation path; quantity >1 and race handling remain open. |
| **PartsDesk - Confirm Physical Return** | PartsDesk user action; oversized current flow | Dataverse “When a row is selected” on Stock Allocations plus confirmation input | Current flow mixes physical receipt and inspection disposition | Stock Allocation, Dataverse Users, inspection result | Receipt fields and allocation status | No confirmed child-flow boundary | **Verified reusable path, later structurally incomplete; verify current enabled state and preserve before refactor.** Nesting reached level 9. Reusable restock was retested; damaged branch was not fully tested; incomplete branch is incomplete/untested. Target replacement is the two actions below. |
| **PD-ACTION – Check In Return** | PartsDesk user action | Selected Stock Allocation in Awaiting Check-In | Record physical custody once and move the allocation to Checked In | Stock Allocation; initiating Dataverse user | Return Received On/By, optional receiving location, status Checked In | Replaces receipt portion of Confirm Physical Return | **Planned 2026-11-18.** Must be idempotent/retry-safe. Checked In remains unavailable for allocation. |
| **PD-ACTION – Inspect Return** | PartsDesk user action | Selected Stock Allocation currently Checked In | Record later inspection and apply one controlled disposition | Checked-in allocation and inspector identity | Inspection fields; Restocked or Quarantined status | Follows Check In Return; later vendor-return/scrap actions remain separate | **Planned 2026-11-18.** Switch: Reusable → Restocked; Damaged/Incomplete/Uncertain → Quarantined; reject unknown results. Only Restocked restores availability. |

## Live-tenant inventory worksheet

Complete this before editing the confusing sync flows.

| Exact live name | Solution | On/off | Trigger | Inputs | Outputs | Tables read | Tables written | Child flows called | Called by | Last successful run | Last failed run | Decision |
|---|---|---:|---|---|---|---|---|---|---|---|---|---|
| _To inspect_ | | | | | | | | | | | | Active / replacement / legacy / unknown |
| _To inspect_ | | | | | | | | | | | | Active / replacement / legacy / unknown |
| _To inspect_ | | | | | | | | | | | | Active / replacement / legacy / unknown |
| _To inspect_ | | | | | | | | | | | | Active / replacement / legacy / unknown |

## Rules for cleanup

1. Do not infer purpose from a similar name; inspect trigger, definition, callers, and run history.
2. Do not run two flows that write the same source entities without a deliberate deduplication/ownership rule.
3. Preserve old flows disabled or clearly labeled until replacement acceptance tests pass.
4. Prefer one job per flow; a child must have explicit inputs, one promised outcome, and a useful success/error response.
5. Use Dataverse alternate keys and upsert only after uniqueness is verified. Upsert handles one table row; it does not automatically synchronize related tables, deletions, or lookups.
6. Keep BlueFolder integration read-only against BlueFolder until specific write-back operations are verified and authorized.
7. BlueFolder sync may update only BlueFolder-sourced rows with matching stable external IDs. Native OpsHub and synthetic test-scenario rows must remain untouched.
8. Record verified behavior, current enabled state, and solution export evidence after each stable milestone.

## November 24 assignment-sync checkpoint

The assignment upsert (exact exported name `INT-BF-Upsert Assignment`) has now passed controlled tenant tests (sequential create/update/no duplicate, Eastern-local → UTC, window change, technician reassignment, invalid technician and SR mismatch rejection). A separate test parent invoked the child and received a success response. See [BlueFolder assignment upsert checkpoint](bluefolder-assignment-upsert-checkpoint-2026-11-24.md) for the exact input/output contract, observed tree, field mappings, test fixture, data cleanup and outstanding caveats.

The [1.0.0.11 solution export baseline](solution-export-baseline-2026-11-25.md) proves that the assignment child and test caller are packaged; the subsequent [1.0.0.12 audit](solution-export-baseline-2026-11-25-v1.0.0.12.md) verifies `RD-AUTO – Tomorrow's Dispatch Review` was added. The new Route Place / Technician Route Day tables are packaged yet not bound in the exported RouteDesk Canvas app. **All six child trigger inputs are required at the trigger schema level** even when update logic permits blank values.

**Do not infer complete BlueFolder → Dataverse end-to-end synchronization.** The user has not yet verified a real ListAssignments source payload feeding the new child, nor a current export containing these newly built definitions. Existing imported assignment times are known stale following a conversion fix; the test sync does not repair all existing rows. Avoid duplicate sync writers and premature production fan-out.

## Latest 1.0.0.12 flow change

The new exported `RD-AUTO-Tomorrow's Dispatch Review` has a **manual** trigger; no Recurrence or Teams/email action is present. Its output is a Compose summary. **Critical date bug:** `addDays(utcNow(),1,'yyyy-MM-dd')` computes tomorrow in UTC and can target the wrong Eastern date during evening runs. See [source audit and proposed expression fix](solution-export-baseline-2026-11-25-v1.0.0.12.md). This reporting flow is not the shared dispatch readiness gate and does not make Canvas Publish safe.

## First parked-session sequence

1. Open the four similarly named sync flows without editing them.
2. Fill the live-tenant worksheet from each flow’s details, definition, child-flow references, and run history.
3. Identify the known working technician/day flow and preserve it.
4. Identify any weekly/date-range parent and whether its failure is configuration, connection, child reference, or logic.
5. Verify the Dataverse Assignment alternate key.
6. Build the smallest one-assignment upsert test beside the legacy flow.
7. Run create-then-update acceptance tests and confirm row count remains unchanged on the second run.
8. Only then extract or replace the next responsibility.
