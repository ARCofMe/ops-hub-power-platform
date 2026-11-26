# RouteDesk dispatch/admin requirements — reconciliation and first delivery slice (2026-11-20)

> **Status:** Stakeholder requirements and repository/source inspection; **not a claim of deployed functionality**. Repository inspected at main commit `026f32ccb4a4e930d493d197643e9b713ccddbea`. Current live Power Apps Studio, Dataverse schema, flow run history and exported solution must be verified before deployment. This record extends—not replaces—the existing roadmap and RouteDesk implementation checkpoints.

## Follow-up: Nov 24–25, 2026 tenant observations (export reconciliation pending)

These are **user-provided Power Automate run results / designer screenshots**, not evidence of a fresh source export or end-to-end dispatch acceptance. They supplement the Nov 20 repository analysis above:

- **BlueFolder assignment sync child:** `INT-BF-CHILD - Upsert Assignment` passed controlled synthetic create, sequential repeat-update with stable GUID, Eastern time conversion, AM→PM window change, technician reassignment, rejection of unknown technician and mismatched SR, and recovery with correct input. The separate `INT-BF-TEST - Call Upsert Assignment` parent successfully called it and received `Succeeded`. **This is integration plumbing, not proof that dispatcher publishing is safe or that all source data has been refreshed.** See [the dedicated upsert checkpoint](../bluefolder-assignment-upsert-checkpoint-2026-11-24.md).
- **Tomorrow dispatch review:** `RD-AUTO – Tomorrow's Dispatch Review` was tested against Dataverse assignments with readiness/route-anchor warnings. Run snapshots included 16–20 assignments and varying exception counts as test inputs/logic changed; missing start/end anchors and deliberate missing-tech/blocker scenarios were exercised. **Current scheduling/notification cadence, exact status, and live definition require export inspection.** An alert is not yet a shared authoritative readiness gate.
- **Schedule/route UI:** User reported continuing work on route-day save/publish and per-technician start/end selectors; avoid upgrading the older source-only publish logic to “fully tested safe scheduler” until a fresh export and controlled conflict/overlap regression test.
- **Historical data issue:** Imported BlueFolder appointments were previously interpreted as UTC instead of Eastern-local. A corrected sample and child conversion were verified; **historical records have not all been refreshed**. Dispatch screens/reviews may still reflect incorrect local times until a verified targeted resync.
- **No verified delivery change** for email-to-ticket, customer date-selection portal, skill/brand hard gates, ZIP hard locks, route optimization, two-technician atomic booking, notification delivery, or centralized authoritative readiness.

**Next baseline needed:** Export the current **unmanaged ARCOM OPS HUB solution** (keep raw ZIP outside Git). Inspect Canvas screen definitions, Dataverse keys/choices and flow definitions/connection references; reconcile against version 1.0.0.10 from Nov 20 before implementing the next dispatcher slice. A solution export does **not** contain Dataverse table data, so verify stale timestamps and record-level behavior separately.

---

## New evidence: solution export 1.0.0.11 (2026-11-25)

[Direct ZIP-to-ZIP comparison](../solution-export-baseline-2026-11-25.md) proves that the previously proposed Waiting Parts (BF) Canvas queue filter is now present in RouteDesk exported source, along with improved BF exclusions and a draft-only work-duration selector. The new `Route Place` and `Technician Route Day` tables and per-tech default place lookups also exist in exported Dataverse schema; **these new tables are not present in RouteDesk Canvas data-source references**, so daily-anchor UI wiring is not established. The exported publisher still uses a non-atomic Canvas `Patch` and lacks technician-overlap enforcement. PM start remains noon in source, despite discussion of 1 PM policy.

The tested assignment child and regression-test caller are **now included** among 12 exported flows. Actual child name: `INT-BF-Upsert Assignment`. The separately tested `RD-AUTO – Tomorrow's Dispatch Review` is **absent** from this export and requires solution-membership verification. These findings supersede any earlier “not yet exported” claims for the assignment child, not the caution about needing runtime validation and a complete backup.

---

## Latest checkpoint: solution export 1.0.0.12 (2026-11-25)

[Offline audit](../solution-export-baseline-2026-11-25-v1.0.0.12.md) confirms the dispatch-review flow is now in the exported solution (13 flows total), closing the **missing flow export** gap. It still uses a **manual trigger**, writes no notification to Teams/email, and calculates "tomorrow" from UTC rather than the Eastern local calendar—likely wrong after 7 PM EST / 8 PM EDT. Correct the target-date expression before scheduling/daily reliance. This is an exception reporter, **not** authoritative dispatch readiness validation, nor a scheduling blocker. No RouteDesk Canvas, FieldDesk Canvas, existing flows, Dataverse tables, or connector files changed from 1.0.0.11.

---

## Readiness gate source audit (2026-11-25)

The **1.0.0.12 RouteDesk Canvas source** has now been inspected specifically for every queue/Mark Ready/planner/draft/publish readiness check. See [source audit, exact choice values, and first shared-decision contract](readiness-centralization-audit-2026-11-25.md).

Key verified drift: there is a hidden older planner refresh path that omits the `ORDER PARTS(Scheduled)` BF exclusion present in the active list/draft/publish checks. All major surfaces duplicate some triage/dispatch-stage/BF status/blocker rules; none is complete eligibility. Current Publish still performs a direct Canvas assignment Patch without a verified overlap/concurrency guard. Build a **read-only single-SR evaluator** first, keep separate appointment feasibility/commit gates, and avoid per-gallery-row cloud calls.

---

## Ownership and non-negotiable boundaries

- **OpsHub** is the shared Dataverse/automation ecosystem, not a competing operator app. **RouteDesk** owns dispatch and office intake, **FieldDesk** technician visits, **PartsDesk** parts workflow, and shared inventory owns inventory availability/locations.
- Keep **Canvas-first RouteDesk** for dispatch; model-driven administration is optional. Do not overwrite working `DispatchQueueScreen`, `RoutePlanningScreen`, `DispatchBoardScreen`, their navigation component, or the live Studio version without an export and regression test.
- BlueFolder remains operationally authoritative during migration, but **Dataverse is the future canonical platform**. Imported BlueFolder IDs/statuses are provenance, not mandatory IDs for native records; no BlueFolder write-back until separately verified.
- Keep service-request lifecycle, visit outcome, assignment/appointment state, triage/readiness, part-line fulfillment, stock custody, payment/warranty, and messaging delivery **separate**. A label such as `Parts Arrived` must not unconditionally mean schedulable.

## Cross-reference: request -> existing asset -> gap / acceptance target

| Dispatch/admin request | Evidence already in repository | State and next work |
|---|---|---|
| Email-to-ticket intake (customer, Samsung, ServiceBench) | `docs/flow-catalog.md`, `docs/routedesk/bluefolder-sync-morning-plan-2026-11-04.md`, `docs/routedesk/bluefolder-location-zone-integration-2026-11-10.md` | **New intake adapters unbuilt.** Separate inbound source/message dedupe, parse/validation and human review. Import **unassigned SRs**, not only a technician/day assignment subset. Reuse a single upsert SR writer. |
| Custom lifecycle/status views | Existing SR `Dispatch Stage` and `Triage Status` choices, `Readiness Blockers`; `docs/routedesk/ui/navigation/DispatchQueueScreen.pa.yaml` | **Partially implemented.** Preserve existing choices; introduce a governed status catalog/transition contract only after metadata inspection. Add saved views for New, Needs Info, Waiting Parts, Ready, Pending Warranty Claim, etc., without treating all as one mutually exclusive status. |
| One-click ready vs parts waiting | `DispatchQueueScreen.pa.yaml` Ready to Schedule/Needs Action/Scheduled/All Requests; `RoutePlanningScreen.pa.yaml` draft rules | **Partial.** Add interim explicit BlueFolder Waiting Parts filter. Build canonical `Readiness Assessment` for production; queue, Add Draft and Publish must agree. |
| Town zones, ZIP locks/flex | `docs/routedesk/discovery-checkpoint-2026-11-09.md`; existing Service Territories, Service Zones, Service Locations, Technician Zone Assignments UI; `docs/routedesk/ui/coverage-tree/README.md` | **Partial territory UI**, no verified ZIP lock, polygon classifier or conflict rules. Keep whole-town base; explicit ZIP lock is a higher-priority exception with audit, date range and override authority. |
| Brand/skill/authorization | Discovery checkpoint and FieldDesk staffing exceptions | **Planned.** Require active verified qualifications; SBB program/remote rules separate from ordinary brand preference. An override cannot silently bypass non-overridable certification/authorization. |
| Proximity and daily anchors | Discovery checkpoint start/end-points model; existing route draft | **Planned.** Start/end configurable per tech/day (home, storage, pickup), not global shop default; travel feasibility after hard constraints. Verify OSRM/geocoder operational integration. |
| Split map and schedule, pin/cards | `docs/routedesk/ui/dispatch-board/DispatchBoardScreen.pa.yaml`, existing SVG concepts | **Board source exists:** technician lanes show saved Assignments and Visits, filtered by activity; it is not yet a verified drag/drop timeline, unscheduled map, or optimizer. Keep board and add map/queue progressively. |
| Publish schedule and conflict prevention | `docs/routedesk/ui/navigation/RoutePlanningScreen.pa.yaml`: `btnRDPublishAppointments` calls `Patch(Assignments,...)` after checks; `DispatchBoardScreen.pa.yaml` reads Assignments | **Source implementation exists, tenant test not evidenced here.** Checks role, triage/stage, BF statuses, blockers, same SR/day, and PublishKey; missing authoritative parts custody, hard skill/ZIP locks, technician overlap, multi-tech atomicity and server-side concurrency. No SMS triggered. |
| Linked 2-tech appointments | Assignments table and visit linkage documented in `docs/fielddesk/data-contract.md` | **Planned.** Preserve same SR and a common appointment/visit grouping identity, book both tech calendars, enforce same window, block publish when only one technician booked. Inspect existing Appointment/Assignment schema first; do not create duplicates blindly. |
| Parts badges on cards | `docs/fielddesk/data-contract.md`: Part Request Lines statuses Requested, Approved, Ordered, Backordered, Received, Cancelled; `docs/partsdesk/*` stock/returns work | **Partial data model.** `Received` means received, **not** proven assigned to van. Show separately supplier status, stock custody/location, and verified ready-for-visit; never infer transfer to tech from a label. |
| Return visit | `docs/fielddesk/data-contract.md` Visits and Assignments linked to SR; `docs/fielddesk-assignment-trip-numbering.md` | **Contracts exist, one-click action unverified.** Create new visit/appointment/assignment under **same** Service Request; do not clone the SR or duplicate customer, photos or history. |
| Email/SMS notifications and job-specific terms | Contact/authority workflow in `docs/routedesk/customer-contact-requirements-2026-11-07.md`; architecture integration boundary | **Planned.** Outbound event only after confirmed booking or verified en-route status, recipient choice must honor contact role/consent, dedupe sends, log delivery and inbound replies; COD credit-card-only vs warranty terms configurable, never assume all contacts are approved recipients. |

## Dispatch decision contract v0 (to be implemented once live metadata is reconciled)

Return structured decision fields, not merely a Boolean:

- `isSchedulable`, `blockers[]` (reason code, source, remediation, severity, owner), `warnings[]`, `evaluatedAt`, `ruleVersion`, `overrideAllowed`, `auditRef`.
- **SR phase:** native SR active/open as applicable; triage complete; verified payment/warranty/authorization and contact/access prerequisites; no unresolved Readiness Blockers; not already booked unless explicit return/scheduling-change action.
- **Return/parts phase:** if parts required, ALL required lines fulfilled and correctly allocated to service location/assigned tech or staged under an explicitly approved pickup plan; unknown custody is **not ready**. Surface Ordered, Backordered, Warehouse, On Van as distinct dimensions.
- **Technician phase:** active/available, required brand/program authorization and skills, second tech when required, territory hard locks vs permitted flex/overrides, no conflicting time interval, capacity.
- **Schedule phase:** requested vs confirmed window, configured AM/PM/All-Day policy (PM start is unresolved: noon vs 1 PM), location-specific daily start/end/pickups, route feasibility.
- **Side effects:** assessment alone does not create assignments or send SMS. On publish, revalidate on authoritative fresh data and write an idempotent booking result; notifications follow only confirmed committed booking events. Work toward a server-side transaction/command; Canvas-only checks are not a concurrency guarantee.

Suggested policy precedence: **hard authorization/safety/qualification and availability** > **manufacturer program** > **explicit ZIP lock** > **town/zone coverage** > **flex preference** > **proximity optimization**. Manager-approved soft-rule overrides require actor, time, reason, and original decision; never silently clear hard blocks.

## Intake architecture

```text
Customer email / Samsung / ServiceBench / manual entry
   -> capture immutable source envelope, attachment references, Message-ID/provider ticket ID
   -> identify existing SR by stable source key (or queue for ambiguity)
   -> parse fields with confidence + per-field provenance
   -> validate customer/site/equipment/brand/model/serial/warranty/contact
   -> incomplete/ambiguous -> Intake Review task (never silent synthetic identifiers)
   -> call shared idempotent SR upsert or native SR-create service
   -> recompute triage/readiness; only authorized scheduling action creates appointment
```

Do not connect the existing technician/day assignment import to the unscheduled queue as its sole feed. Its filtered set cannot represent unassigned work. Inspect connector operations and existing SR import before designing a second writer.

## Schedule/visit identity

- **Service Request:** enduring customer/appliance/complaint/history aggregate.
- **Appointment:** one service occurrence with confirmed window and scheduling/notification history (may be existing table or an identity grouping across Assignment rows—verify tenant).
- **Assignment:** technician's booking to that occurrence; one or more techs for the same service occurrence.
- **Visit:** actual recorded technician work (arrival/departure, outcome, photos/notes) linked back to SR/appointment/assignment per current contracts.
- **Create Return Visit:** adds a new service occurrence on the same SR, preserves history, checks required parts/staffing, and leaves original records intact. Avoid assuming a cloned SR is necessary.

## Next implementation sequence (dependency order)

**Slice 0 — Preserve + inspect (no writes):** export current unmanaged solution/Canvas and flow definitions, capture actual Dataverse names/keys and status choices, test baseline queue filters, route draft, publish and board. Inventory flows and turn states; record which screen is authoritative in Studio versus repository artifact.

**Slice 1 — Fix queue distinction now:** add a narrowly labeled `Waiting Parts (BF)` queue filter using only known source status values. Test against Waiting Parts, ORDER PARTS(Scheduled), Ready, Scheduled and no unrelated matches. This is a transitional **source-status filter**, not inventory-backed ready proof.

**Slice 2 — Authoritative dispatch readiness:** one shared assessment output used by queue, Add Draft and Publish; verify payment/warranty/parts/access blockers; demonstrate that no UI path bypasses it. Prefer server-side evaluator/command or Dataverse-backed assessment over multiple duplicated Canvas formulas. Reconcile existing blocker/part tables first.

**Slice 3 — Safe single-tech publish:** recheck role and readiness at action time; detect overlap, source identity and duplicate retries atomically; write assignment and event without changing BF. Verify board reflects published appointment and FieldDesk displays it, and retry does not duplicate.

**Slice 4 — Territory/qualification and multi-tech:** add verified skills, program/ZIP locks and flex; then paired booking and conflict testing; only then enable time/proximity recommendations and map-based scheduling.

**Slice 5 — Native and email intake, returns and communications:** shared ingestion adapter and review, same-SR return action, notification templates/two-way logs/opt-out, and provider integration. Pilot against test sources before automation.

## Acceptance tests to record (do not check off without run evidence)

1. **Unscheduled source ticket** appears in RouteDesk despite no technician/day assignment, imports twice without a second SR, does not overwrite an office-owned Dispatch Stage, and does not modify BlueFolder.
2. **Interim Waiting on Parts filter** matches only documented BF waiting values and is plainly marked as source-only; Ready filter still excludes unresolved blockers.
3. **Parts custody:** Ordered and Backordered remain not ready; Received in warehouse is not automatically On Tech Van; an explicitly fulfilled/allocated part may clear only its own parts prerequisite, not payment/warranty/access blockers.
4. **Publish:** one eligible single-tech test SR creates exactly one Assignment and appears on Dispatch Board and FieldDesk; same PublishKey retry is idempotent; overlapping technician interval is rejected with reason. Do not count `Already published` as a new booking.
5. **Two-tech:** one SR/service occurrence creates two coordinated technician bookings; if either is ineligible/conflicted, no orphan booking is left.
6. **Return:** same SR number and prior notes/photos/visits remain accessible; new service occurrence has unique appointment identity and correct required parts.
7. **Geography:** ZIP locked tech wins over ordinary whole-town preference when qualified/available; geography exceptions logged; unqualified technician always blocked.
8. **Comms:** only confirmed appointment sends a consented, appropriately addressed notification; retry and reschedule do not duplicate/contradict messages; correct COD/warranty disclaimer; inbound reply visible with audit trail.
9. **Regression:** `DispatchQueueScreen`, `RoutePlanningScreen`, `DispatchBoardScreen`, cover-tree zone editing, Contacts, FieldDesk/PartsDesk references, shared `cmpOpsNavigation` and preexisting sync flows still work.

## Known hazards / outstanding validation

- Readiness currently reimplemented in multiple Power Fx locations; related-table Filters and local collections can hit delegation/data-row limits.
- Current publish logic checks `Assignment Name = PublishKey` and SR/day but not proven atomic uniqueness or technician overlap; should not be described as safe double-booking prevention.
- Current board loads assignments into a local collection and may omit results beyond Canvas row limits; it is **not** a fully scalable timeline yet.
- Existing `Received` part-line status is not proof of van possession.
- No verified geocoding/OSRM, polygon editing/publishing, hardware skills registry, communication opt-ins, inbound email ingestion, or multi-tech booking in the reviewed repo files.
- Studio is authoritative where the repository contains reconstructed YAML rather than a fresh exported, deployment-tested solution. Do not treat a PR merge as a tenant deployment.
- Avoid introducing a parallel status system or a second independent SR writer until ownership and migration contracts are settled.

## Source references

- `README.md`, `docs/architecture.md`, `docs/roadmap.md`, `docs/flow-catalog.md`
- `docs/routedesk/discovery-checkpoint-2026-11-09.md`, `docs/routedesk/route-planner-checkpoint-2026-11-07.md`, `docs/routedesk/bluefolder-location-zone-integration-2026-11-10.md`
- `docs/routedesk/ui/navigation/DispatchQueueScreen.pa.yaml`, `docs/routedesk/ui/navigation/RoutePlanningScreen.pa.yaml`, `docs/routedesk/ui/dispatch-board/DispatchBoardScreen.pa.yaml`
- `docs/routedesk/ui/coverage-tree/README.md`, `docs/routedesk/ui/components/cmpOpsNavigation.pa.yaml`, `docs/fielddesk/data-contract.md`, `docs/routedesk/customer-contact-requirements-2026-11-07.md`
