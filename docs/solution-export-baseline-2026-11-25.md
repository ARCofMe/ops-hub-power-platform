# ARCOM OPS HUB solution 1.0.0.11 — export review (2026-11-25)

**Historical snapshot:** [Solution 1.0.0.12](solution-export-baseline-2026-11-25-v1.0.0.12.md) adds the previously missing `RD-AUTO-Tomorrow's Dispatch Review` flow. The statement below that this flow was absent is **specific to 1.0.0.11**. RouteDesk and FieldDesk Canvas files remain unchanged in 1.0.0.12.

**Evidence:** Direct offline comparison of user-provided `ARCOMOPSHUB_1_0_0_11.zip` and `ARCOMOPSHUB_1_0_0_10.zip`, including `customizations.xml`, `solution.xml`, cloud-flow definitions, and nested RouteDesk/FieldDesk Canvas `.msapp` source. **No live tenant inspection, flow execution, clean import, deployment, or Dataverse data inspection was performed in this export audit.** Session-run tests are separately documented in [BlueFolder assignment checkpoint](bluefolder-assignment-upsert-checkpoint-2026-11-24.md).

## Exact package delta

| Component | 1.0.0.10 | 1.0.0.11 | Verified change |
|---|---:|---:|---|
| Dataverse tables | 32 | 34 | + `cr746_RoutePlace`, `cr746_TechnicianRouteDay` |
| Cloud flows | 10 | 12 | + `INT-BF-Upsert Assignment`, `INT-BF-TEST - Call Upsert Assignment` |
| Canvas apps | 2 | 2 | RouteDesk changed, FieldDesk unchanged byte-for-byte |
| Model-driven apps | 2 | 2 | Count unchanged |
| Custom connectors | 1 | 1 | BlueFolder connector files unchanged byte-for-byte |
| Connection references | 4 | 4 | Same reference entries |
| Missing-dependency entries | 7 | 7 | Remain; importability not certified |

All ten preexisting workflow JSON files are byte-for-byte unchanged. Both new workflow entries are marked active in the **exported** metadata. The existing `RouteDesk - Scheduled BlueFolder Sync` is marked inactive in the export; tenant state/runtime still require confirmation.

**Export gap:** `RD-AUTO – Tomorrow's Dispatch Review` (reported tested in tenant) is **not among the 12 exported flows**. Neither is the proposed `INT-BF - Sync Tech Assignments` parent. Check solution membership rather than assuming these flows do not exist. A solution export **does not contain Dataverse rows**.

## New route-anchors data model

- `cr746_RoutePlace`: name, type, street address, city/state/ZIP, technician and active flag. No explicit latitude/longitude columns in this new table.
- `cr746_TechnicianRouteDay`: technician, route date, **required** start and end place, optional pickup place; alternate key `cr746_technicianroutedate` on route date + technician (runtime key-index health unverified).
- `arcom_Technician` gained `cr746_defaultstartplace`, `cr746_defaultendplace` and `cr746_defaultpickupplace`. Previously existing vehicle-related table XML changed, but no additional field logical names were added to those existing vehicle tables.

**Important wiring boundary:** Neither `Route Places` nor `Technician Route Days` appears in the exported RouteDesk Canvas data-source list or screen formula source. The tables are real package schema, but there is **no exported evidence of working RouteDesk daily start/end/pickup selectors**. Do not mark missing-anchor dispatch review exceptions solved.

## RouteDesk Canvas changes

Byte comparison of the nested RouteDesk `.msapp` identified source edits to just two screen YAML files:

- `DispatchQueueScreen`: **Waiting Parts (BF)** selection now matches both `Waiting Parts` and `ORDER PARTS(Scheduled)`; Ready filtering excludes Scheduled/Closed/Completed/CANCELLED as well as waiting-part states; triage controls and blocker refresh improved. This closes the previously documented *source-only* Waiting Parts filter gap in the new export.
- `RoutePlanningScreen`: new draft service-duration selector (30/60/90/180 min, default 60), aggregate draft-work minutes, stop-card estimate text and technician/date existing-assignment AM/PM/All-Day counts; layout/theme changes.

`DispatchBoardScreen` and the FieldDesk Canvas package are unchanged between 1.0.0.10 and 1.0.0.11. RouteDesk `Properties.json` reports 0 parser and 0 binding errors, **not** a runtime test.

**Remaining source-proven gaps:**

1. Planner still defines **PM as noon–5 PM** (`PM (noon - 5 PM)`, start hour 12). Recent operational discussion used **1–5 PM**. Confirm the contractual window.
2. `EstimatedServiceMinutes` is in the **draft collection only**; the publish `Patch(Assignments,...)` does not persist it.
3. Queue, Add Draft and Publish repeat separate BF status, triage and readiness-blocker checks, not one authoritative assessment of real parts custody, warranty/payment, technician qualification, territory or conflicts.
4. Publishing uses direct Canvas `Patch`, checking PublishKey and SR/day; **no server-side atomic protection, overlap check for a technician, or capacity feasibility** verified.
5. The new route-place/day tables are not bound in the exported Canvas UI. Geocoded town geometry, ZIP hard locks, skills/Samsung SBB enforcement, route optimization, two-technician coordinated booking, email/portal intake and messaging are **not evidenced by these package definitions**.

## Assignment child: now exported

Actual workflow name in `customizations.xml`: **`INT-BF-Upsert Assignment`**, although earlier session documentation called it `INT-BF-CHILD - Upsert Assignment`. Look for the **exported name** in Solutions; do not silently rename live flows.

The exported child definition contains the six BF inputs, Eastern-local start/end conversion, BF-key assignment lookup, one-match update/zero-match guarded create, technician/SR reference validation and response. The test parent references this child and returned `Succeeded` with the synthetic BF assignment ID during controlled session tests.

**Trigger caveat:** the exported manual trigger schema marks **all six text keys required**, even though update-branch conditions permit blank technician/SR/window *values*. Omitted properties may be rejected before action execution; do not claim omitted keys are supported. Current implementation is native Dataverse List rows + condition + Update/Add, **not atomic upsert**. Source API date normalization, concurrency/retry behavior, full historical timestamp backfill, and real BF ListAssignments integration remain unverified.

## Dispatch priority after this export

1. Preserve 1.0.0.11 ZIP **outside Git**; locate/add the missing dispatch-review flow to the appropriate solution and inspect its live state.
2. In Studio, regression-test the newly exported Waiting Parts/Ready/Add Draft/Publish queue behavior. Resolve noon-vs-1 PM scheduling policy.
3. Wire/verify the new Technician Route Day and Route Place tables with daily origin/end/pickup selection, fallback defaults, and saved records. Validate alternate-key repeat saves and missing-anchor review.
4. Implement **one central, authoritative dispatch readiness assessment** (including parts custody, financial/warranty blockers, skill/brand/ZIP hard rules and appointment conflict), shared by queue, draft and publish.
5. Strengthen publish into a server-validated, overlap-safe, idempotent scheduling action; persist/use service estimates and route anchors before optimization.
6. In parallel after source inspection, build real BlueFolder ListAssignments parent → normalized input → tested upsert child, then reconcile historic five-hour import shifts without overwriting native records.
7. Run full synthetic SR → ready → draft → publish → board → FieldDesk regression and a clean-environment import rehearsal before promoting the solution.

**Status rule:** An exported formula/table establishes source presence, not working service behavior; a live flow test establishes that test path, not complete production readiness.
