# RouteDesk — readiness logic source audit and first shared-decision contract

**Audit date:** 2026-11-25 (Eastern).  
**Authoritative inspected artifact:** User-provided unmanaged Power Platform solution `ARCOMOPSHUB_1_0_0_12.zip`; nested `CanvasApps/cr746_routedesk_2215b_DocumentUri.msapp` and `customizations.xml`. Source files reviewed: `Src\\DispatchQueueScreen.pa.yaml` and `Src\\RoutePlanningScreen.pa.yaml`. **These are exported source snapshots, not proof of the currently edited Studio app; the user subsequently added Route Place and Technician Route Day data sources and verified route-day behavior after this ZIP.**

**Decision:** Do **not** replace working Canvas controls or implement multiple independent copies of readiness. Build one read-only, source-of-truth service-request assessment first; keep appointment feasibility and atomic publish as separate later steps. Do not promote a Canvas-only formula check into a concurrency claim.

## November 26 implementation checkpoint

`RD-CHILD - Assess SR Readiness` was built in the solution and manually run against the synthetic Service Request `TEST-INTBF-SR-001`. The run used a text Dataverse GUID input, a Service Request row lookup, a filtered Readiness Blocker lookup limited to one row, a Compose step for reason codes, and a response action.

| Output key | Reported value |
|---|---|
| `canmarkready` | `"False"` |
| `isreadytoschedule` | `"False"` |
| `blockercodes` | `TRIAGE_INCOMPLETE` |
| `warning` | `PAYMENT_WARRANTY_NOT_YET_ASSESSED` |
| `ruleversion` | `sr-readiness-v0` |

This confirms the incomplete-triage case from the acceptance matrix based on the reported manual run. The response payload represented both readiness flags as strings. Verify their types in a calling flow before using them in conditions. The stage check is applied to `isReadyToSchedule` and currently has no separate reason code.

The user confirmed the following follow-up manual tests.

| Test state | `canMarkReady` | `isReadyToSchedule` | Blocker codes |
|---|---|---|---|
| Complete triage, Ready to Schedule stage, permitted BlueFolder status, no active blockers | True | True | None |
| Same request with an Open readiness blocker | False | False | `OPEN_READINESS_BLOCKER` |
| Same blocker moved to Resolved | True | True | None |

Next test an In Progress blocker, both BlueFolder waiting-parts statuses, and the stage-only gate. Parent-flow invocation and live Canvas integration are pending. Capture the flow definition in the next solution export.

## Current gate locations — exact evidence in 1.0.0.12

| Surface | Exported control/property | Checked prerequisites / outcomes |
|---|---|---|
| Dispatch Queue | `DispatchQueueScreen` → `galServiceRequests.Items` (~lines 129–195) | `Ready to Schedule` requires Dispatch Stage = Ready to Schedule, Triage Status = Complete, BF Status not Waiting Parts / ORDER PARTS(Scheduled) / Scheduled / Closed / Completed / CANCELLED, no Open/In Progress Readiness Blockers. `Needs Action` uses a wider filter. |
| Mark Ready | `DispatchQueueScreen` → `btnMarkReadyToSchedule.DisplayMode` and `.OnSelect` (~1494–1616) | In OnSelect, refreshes data then checks blockers, BF statuses, triage; patches only `Dispatch Stage` to Ready to Schedule. Disable expression does not re-query blockers; OnSelect does. |
| Planner list on load | `RoutePlanningScreen.OnVisible` (~lines 14–74) | Excludes Scheduled/Closed/Completed/CANCELLED from base list; derives `IsPlannerReady` using blockers, both BF waiting-part statuses, triage and Dispatch Stage. |
| Planner refresh | `icoPlannerRefresh.OnSelect` (~lines 290–357) | Mirrors OnVisible largely. |
| Older hidden refresh | `btnPlannerRefresh.OnSelect` (~lines 380–442; `Visible=false`) | **Drift:** excludes only Scheduled/Closed, and tests BF Waiting Parts but **omits ORDER PARTS(Scheduled)**. Do not enable/reuse as-is. |
| Draft action | `btn...Add to Draft Route.OnSelect` (near lines 912–1042) | Re-reads SR/blockers. Rejects BF forbidden statuses, incomplete triage, stage not Ready and active blockers; only prevents duplicates **within the local draft collection**. Does not validate all technician/date feasibility. |
| Publish action | `btnRDPublishAppointments.OnSelect` (~1938–1993) | Re-checks SR, tech, future time, BF status, triage, Dispatch Stage, blockers, native assignment for same SR/day; creates via Canvas `Patch(Assignments, Defaults(Assignments), ...)`. **No server transaction, technician interval-overlap guard, hard qualification/ZIP check, or verified native unique PublishKey.** |
| Review report | `RD-AUTO-Tomorrow's Dispatch Review` from solution export | Reports missing service address, Open/In Progress Readiness Blockers, missing technicians and route anchors. It **does not block Publish**, nor establish complete eligibility. |

**Observed risk:** Several near-identical implementations can diverge. The older hidden refresh path demonstrably has different BF statuses. `Ready to Schedule` choice is a workflow stage marker, **not a proof** that related warranty/payment/part/authorization criteria were evaluated.

## Real Dataverse metadata confirmed from customizations.xml

| Table | Logical column | Values relevant here |
|---|---|---|
| Service Requests (`arcom_ServiceRequest`) | `cr746_triagestatus` | Not Started `151650000`; In Progress `151650001`; Complete `151650002` |
| Service Requests | `cr746_dispatchstage` | Needs Triage `151650000`; Awaiting Readiness `151650001`; Ready to Schedule `151650002`; Scheduling in Progress `151650003`; Scheduled `151650004`; Reschedule Required `151650005`; Dispatch Complete `151650006` |
| Service Requests | `arcom_bluefolderstatus` | **Text**, not a numeric choice. Existing prohibited strings include `Waiting Parts`, `ORDER PARTS(Scheduled)`, `Scheduled`, `Closed`, `Completed`, `CANCELLED`. Preserve source exact text; do not invent equivalences. Blank BF status should not automatically disqualify a future **native** SR. |
| Readiness Blockers (`cr746_ReadinessBlocker`) | `cr746_blockerstatus` | Open `151650000`; In Progress `151650001`; Resolved `151650002`; Cancelled `151650003`. Only first two are active blockers. |
| Readiness Blockers | `cr746_blockercategory` | Parts `151650000`; Customer Information `151650001`; Authorization `151650002`; Scheduling `151650003`; Technical Review `151650004`; Other `151650005` |
| Readiness Blockers | `cr746_servicerequest` | Lookup to Service Request |
| Part Request Lines | `arcom_partstatus` | Requested/Approved/Ordered/Backordered/Received/Cancelled. **Received alone is not on-technician readiness.** |
| Stock Allocations | `cr746_allocationstatus` | Reserved, Issued, Released, Consumed, Returned to Vendor, Scrapped, Awaiting Check-In, Checked In, Restocked, Quarantined |

**Evidence limitations:** The exported Service Request table contains no confirmed explicit payment-verification or full warranty-entitlement fields. Authorization may be represented in Readiness Blockers or elsewhere. Do not silently assume that absence of an explicit blocker means all of those operational prerequisites passed.

## Split readiness from appointment feasibility

### Phase A — Service Request eligibility (reusable, read-only)

Proposed result:

```json
{
  "serviceRequestId": "<Dataverse GUID>",
  "canMarkReady": false,
  "isReadyToSchedule": false,
  "blockerCodes": ["TRIAGE_INCOMPLETE", "BF_WAITING_PARTS", "OPEN_READINESS_BLOCKER"],
  "warnings": ["PAYMENT_WARRANTY_NOT_YET_ASSESSED"],
  "evaluatedAtUtc": "<UTC timestamp>",
  "ruleVersion": "sr-readiness-v0"
}
```

`canMarkReady` applies the *pre-stage* gates: SR exists; triage complete; BF status not in the blocked list; no Open/In Progress Readiness Blockers. If already Ready, return an idempotent/already-ready outcome rather than creating a second transition. `isReadyToSchedule` additionally requires Dispatch Stage = Ready to Schedule (and all pre-stage gates). Emit **explicit reason codes**, not one opaque Boolean. For native non-BF records with no BF status, allow the field to be absent; use native lifecycle controls.

**Do not call this “complete dispatch-ready” while parts custody, customer authorization/payment/warranty and other needed evidence are not yet wired.** Until those data contracts are verified, return an explicit not-yet-assessed warning / fail-closed policy where the business requires proof. Decide whether missing service address is a blocker or warning through an operational test; current report warns, while queue/draft/publish do not block it.

### Phase B — Appointment feasibility (separate input dimensions)

Requires Service Request eligibility **plus** proposed technician, route date/window and possibly paired tech; validates active/available tech, brand/program/skill/SBB authorization, territory/ZIP rules and overrides, date-specific start/end/pickups, existing overlapping interval, capacity/estimated service time, customer promise and geocoded address. Some dimensions are not yet in the current app schema/workflow. Return detailed reasons and explicitly unknown states.

### Phase C — Commit/publish

A server-side action re-reads live authoritative records and re-evaluates both gates **at commit time**; create assignment(s) with repeat-safe identity and overlap protection. The existing Canvas `Patch` is **not atomic** and must not be considered race-safe. Retain current flow until an independently tested replacement has passed all regression cases.

**Queue scale consideration:** Do not call a single-SR cloud flow for each gallery row. Eventually present a stored/delegable readiness projection for queue views (with freshness/invalidation), and re-run the authoritative evaluator for actions. Merely pasting the same formula into several Canvas controls is not centralization.

## Minimal next implementation slice (without changing RouteDesk yet)

Build a separate **read-only** solution child `RD-CHILD - Assess SR Readiness`, initially triggered manually with one **Dataverse Service Request GUID** Text input. Do not overwrite `RD-AUTO-Tomorrow's Dispatch Review` or any BlueFolder sync writer.

```text
Manually trigger a flow
    Service Request ID (Text, Dataverse GUID)
  |
  +-- DV - Get Service Request
  |      Dataverse: Get a row by ID
  |      Table: Service Requests
  |      Row ID: input GUID
  |
  +-- DV - List Active Readiness Blockers
  |      Dataverse: List rows / Readiness Blockers
  |      Filter: _cr746_servicerequest_value eq <GUID>
  |              and (cr746_blockerstatus eq 151650000
  |                   or cr746_blockerstatus eq 151650001)
  |
  +-- EVAL - SR Readiness [pure decision steps]
  |      BF prohibitions, triage, stage, blocker count
  |      Structured blocker codes + warnings
  |
  +-- Respond to a Power App or flow
         Ready flag, blocker codes, rule version, evaluation time
```

On the first iteration, keep the known v0 rules and return only a read-only result. **Do not change Dispatch Stage, Assignments or Readiness Blockers.** After validating against selected test SRs, add a Power Apps (V2) wrapper/action or equivalent supported invocation; plan separate queue projection so galleries do not query a flow per card.

## Acceptance matrix before connecting a UI

| Synthetic / controlled test | Expected |
|---|---|
| Ready stage + complete triage + permitted BF status + zero active blockers | `isReadyToSchedule=true` under v0 *only*, with unverified policy warning |
| BF `Waiting Parts` | false + `BF_WAITING_PARTS` |
| BF `ORDER PARTS(Scheduled)` | false + `BF_WAITING_PARTS` |
| BF `Scheduled` / `Closed` / `Completed` / `CANCELLED` | false + `BF_NOT_ELIGIBLE` |
| Triage Not Started / In Progress / blank | false + `TRIAGE_INCOMPLETE` |
| One Open blocker | false + `OPEN_READINESS_BLOCKER` |
| One In Progress blocker | false + `OPEN_READINESS_BLOCKER` |
| Only Resolved/Cancelled blockers | blocker status alone does not prevent v0 readiness |
| Dispatch Stage not Ready | `canMarkReady` possibly true, but `isReadyToSchedule=false` |
| No BF ID/status on a native SR | Evaluate native stage/triage/blockers; do not categorically reject |
| Bad/missing SR GUID | Explicit failure, never “Ready” |
| Missing parts/payment/warranty proof | Never present “all verified” without a verified evidence and policy source |

## Implementation boundaries and next source checkpoint

1. **First studio action:** create only the read-only `RD-CHILD - Assess SR Readiness` skeleton through `DV - Get Service Request`; save, do not run against an unknown ID. Existing synthetic test SR `TEST-INTBF-SR-001` can be used after selecting its actual Dataverse GUID (`68b9c4a6-64e8-f111-84e9-70a8a5af3252` from earlier test output).
2. Then add `DV - List Active Readiness Blockers`, evaluate outputs and test v0 results against known records. Avoid making large unsupervised changes to Canvas. 
3. On acceptance, decide and verify how to expose this same authority to queue, Mark Ready, Add Draft and Publish, with server-side commit checks and no gallery-per-record N+1 calls.
4. Inspect current tenant/source after the last 1.0.0.12 export before publishing to users; existing technician route day Save/Reload work happened later.
