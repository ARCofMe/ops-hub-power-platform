# Platform Roadmap

This roadmap is the central product/status reference for the ARCoM Power Platform rebuild. It tracks direction rather than fixed delivery dates. GitHub issues/PRs should carry implementation-level work; this document records confirmed workflow requirements, current status, sequencing, open decisions, and exit criteria.

_Last updated: 2026-10-14_

## Status legend

- **Confirmed** — workflow requirement established from real operations.
- **In progress** — implementation exists or is actively being developed, but the end-to-end workflow is not yet accepted.
- **Planned** — understood requirement, not yet implemented.
- **Needs discovery** — office/vendor/API behavior must be verified before implementation.
- **Future** — intentionally deferred.

## Product boundaries

- **FieldDesk** — technician execution: today's work, visit lifecycle, documentation, photos, parts usage/request handoff, customer approval/signature, and field exceptions.
- **RouteDesk** — dispatch/service-management: assignment, day board, route quality, schedule exceptions, parts-readiness awareness, and customer scheduling coordination.
- **PartsDesk** — parts operations: requests, ordering, receiving, assignment/staging, returns/DOA/cores, replenishment, and the operational inventory surface.
- **Ops Hub / Dataverse** — shared workflow/data layer and integration/orchestration boundary.
- **Customer Portal** — future customer-facing request/scheduling surface. It proposes acceptable dates/windows; RouteDesk remains responsible for operational feasibility and confirmation.

---

## Discovery update — 2026-10-14: pre-visit triage and readiness handoff

- **Confirmed:** RouteDesk/office intake owns pre-visit triage. Use questions conditioned by appliance/subtype, complaint, brand/model, and installation rather than one generic mandatory checklist. First-time fix is the primary goal.
- **Confirmed:** PartsDesk processes receipt and signals **Ready to Schedule** when all required parts are ready and other blockers are clear. Dispatch controls the calendar; prebooked return appointments require separate consideration.
- **Confirmed:** FieldDesk produces technician visit outcomes (Need Parts, Completed, Reschedule/exception), not receiving, tracking, or purchasing status updates.
- **Confirmed:** Waiting on Customer and Waiting for Payment can block a parts-ready job. Exact BlueFolder status values (including in-transit status) and any write-back behavior need verification. Receipt must not blindly overwrite a blocker.
- **Confirmed examples:** stacked laundry installation and wall-oven corner access change service preparation; symptom questions may include available power, water, blinking lights and fault codes.
- **Proposed:** model parts readiness, scheduling blockers and appointment state separately within shared workflow data; evaluate rules-based status suggestions only after status ownership is established.
- **Record / open questions:** [2026-10-14 triage + parts-to-dispatch discovery](triage-parts-dispatch-discovery-2026-10-14.md).

---

# Current platform status

## BlueFolder projection + FieldDesk vertical slice — In progress

- BlueFolder JSON integration boundary operational.
- Service Requests and Assignments synchronize into Dataverse.
- Sync supports create-if-missing and update-existing behavior.
- Technician mapping is established.
- FieldDesk Today reads real Dataverse assignments/service requests.
- Flexible job cards are being refined.
- A real workweek dataset is available for development/testing.
- Child-flow assignment retrieval has been exercised successfully with real assignment data.

### Immediate platform exit criteria

- Document and verify idempotent multi-day/workweek sync.
- Confirm assignment/service-request relationships on create and update.
- Prove a real BlueFolder assignment reliably opens the correct FieldDesk service request.
- Preserve appointment-window display independently of future RouteDesk route order.
- Establish repeatable solution export/source-control process.

---

# FieldDesk

## Alpha 1 objective

A technician can open a real assignment, work the appointment, document it, capture required evidence/signoff, and finish the visit without needing BlueFolder for the normal field workflow.

## 1. Assignment -> Service Request — In progress / immediate next build slice

- Load real BlueFolder assignments.
- Display today's assignments cleanly.
- Select an assignment and resolve/open the correct Service Request.
- Populate customer/job/appointment information needed by the tech.
- Handle missing/bad assignment data gracefully.

**Acceptance:** tap a real assignment and reliably land on the correct job.

## 2. Visit lifecycle — Planned / Alpha 1 blocker

- Start Visit records actual start time.
- Prevent accidental duplicate starts.
- Track active visit state.
- Finish Visit records actual end time.
- Support field outcomes including Completed, Need Parts, No Defect Found, and defined exceptions.
- Technician completion remains separate from administrative Service Request closure.
- Need Parts ends the technician's current visit/assignment, stops the timer, saves visit records, and leaves the Service Request open for parts fulfillment and a later visit.
- Prefer mapping to existing BlueFolder statuses rather than creating duplicate semantic statuses.

## 3. Structured technician write-up — Planned / Alpha 1 blocker

Capture structured data for:
- customer complaint
- diagnosis
- work performed
- parts used
- parts needed
- DOA/damaged parts
- warranty/COD status
- manufacturer case/reference numbers
- technician notes

Generate the BlueFolder/customer-facing billing-summary-style write-up from structured data rather than using one free-text field as the underlying system of record.

## 4. Photos — In progress / Alpha 1 blocker

- Before / After / Other photo types.
- Caption/notes.
- Correct Service Request association.
- Review existing job photos.
- Verify reliable capture/save/upload behavior on technician Android tablets.

## 5. Parts handoff — Planned / Alpha 1 blocker

FieldDesk records field facts, not purchasing/accounting:
- part number
- quantity
- description
- price where applicable
- Used
- Needed
- DOA
- Damaged
- Not Used
- Replacement Needed
- Hold existing parts

Samsung/vendor invoice and inventory-lot accounting must not burden the field technician.

## 6. Pre-service acknowledgment / property-damage waiver — Confirmed / Alpha 1 blocker

On the initial on-site visit, before service work begins, FieldDesk should present a separate pre-service acknowledgment/waiver covering the risk of incidental damage to the appliance surroundings during access, movement, diagnosis, or repair (for example flooring, walls, cabinetry, counters, trim, or other nearby property).

Requirements:
- use the company's existing pre-service waiver/form; FieldDesk needs to present it and capture acknowledgment/signature rather than author new waiver language
- apply the waiver step to residential visits; commercial accounts/visits (for example Lowe's) skip it
- prompt for the waiver on every applicable residential visit, ideally before service work begins
- capture customer/authorized-adult signature when available
- capture signer name and signature timestamp
- associate the acknowledgment with the Service Request and specific visit
- preserve the exact waiver version/text accepted for audit/history
- do not treat this as the end-of-visit work authorization/signature; they are separate acknowledgments
- the waiver is expected but **not a hard workflow gate**: allow the technician to continue when the customer/authorized adult is unavailable
- when unsigned, require an explicit reason/state such as Customer Unavailable / Unable to Sign or Customer Declined rather than silently skipping the step
- commercial/non-residential exemption and unsigned residential exceptions should remain visible in the visit record

**Target flow:** Open Job -> Start Visit / arrival -> Pre-Service Waiver -> Service Work -> Customer Completion / final signature.

## 7. Customer completion — Planned / Alpha 1 blocker

- Show work performed and recommendations.
- Itemized approve/decline for quoted work.
- Record approval method: verbal or signed.
- Capture approval timestamp and technician.
- Capture one customer signature at the end of every appointment whenever possible.
- Explicit Customer Unavailable / Unable to Sign reason instead of generic N/A.
- Preserve service-fee/labor context.

### COD / labor rules to preserve

- Out-of-warranty service fee: $200 non-refundable upfront before first dispatch/visit.
- Initial appointment: first hour is covered by the service fee.
- Time beyond the first hour and subsequent trips: $100/hour.
- Extra-man fee may apply for two-tech work.
- For out-of-warranty/COD work, a required second technician/helper may trigger an additional extra-man charge. FieldDesk should capture **Extra-Man Fee Applicable** (and whether it was disclosed/approved where needed) as a billing fact tied to the staffing requirement; do not hard-code or calculate the fee amount until the pricing rule is explicitly configured.
- Warranty-to-COD conversion may require the technician to collect the service fee on site.
- Do not over-automate billing in the first alpha; preserve enough structured facts to support it correctly.

## 8. BlueFolder write-back — Needs verification / Alpha 1 gate

Verify actual supported write operations individually:
- status
- billing summary/write-up
- visit timestamps
- parts information
- other required Service Request fields
- photos

Define an explicit fallback for anything BlueFolder cannot accept. Assignment reads do not prove write-back support.

## Alpha 1 acceptance test

Run multiple real appointments through:

Today -> Job -> Start Visit -> Diagnose/Repair -> Parts -> Photos -> Write-Up -> Customer Approval/Signature -> Finish Visit -> BlueFolder/Ops Hub handoff

Normal field documentation should not require duplicate entry into BlueFolder.

## FieldDesk exceptions — Confirmed / planned

FieldDesk must support real appointments where service cannot proceed normally. Exceptions should capture a structured reason, technician notes/evidence where appropriate, office handoff, and the required next action rather than forcing the technician to misuse Completed or Need Parts.

### No Answer / Customer Not Home

Current operational workflow:
1. Technician arrives and cannot reach the customer.
2. Technician notifies the office.
3. Office attempts to contact the customer, typically by phone and/or email, and tells them the technician is on site.
4. Technician remains on site for approximately 15 minutes after notification/contact attempts.
5. If the customer still cannot be reached, the technician leaves.
6. Appointment requires customer/office rescheduling.

FieldDesk should eventually make this a defined exception flow and preserve arrival/contact/wait/leave timestamps where useful without requiring the technician to manually reconstruct the sequence in notes.

### Unit Not in Serviceable Position / Access Blocked

Service may be impossible even when the customer is present. Examples include:
- stacked washer/dryer where the dryer must be removed and no assistance is available
- refrigerator enclosed by cabinetry or installation conditions that prevent removal/access
- other installation/access conditions that prevent safe or practical service

Requirements:
- distinct exception reason such as **Unit Not Serviceable/Accessible**
- technician can document the specific access/installation problem
- photos may be attached when useful
- capture the required corrective action before the return visit when known
- route to office/reschedule workflow
- support cases where a second technician/helper may be required on the return visit

This is different from No Answer: the customer may be present, but the appliance/site condition prevents service.

### Exception outcome model — Confirmed

Exceptions are visit outcomes, not administrative closure states. FieldDesk should capture the field event once and hand the resulting work to RouteDesk/office staff.

Initial outcome/reason set:
- **No Answer / Customer Not Home** — tech arrived, office/customer contact attempted, 15-minute wait policy observed, then leave and reschedule.
- **Unit Not Serviceable / Accessible** — appliance/site conditions prevent safe or practical service.
- **Second Technician / Helper Required** — service cannot proceed until appropriately staffed; may be selected as a required corrective action for a non-serviceable/access exception.
- **Warranty -> COD Conversion** — job was dispatched as warranty, but the on-site finding is not payable/covered under the manufacturer program and responsibility shifts to the customer. Preserve the original warranty context and record the conversion rather than silently replacing it.
- **Other Field Exception** — temporary escape hatch requiring technician notes; review usage before promoting recurring reasons to first-class choices.

### Warranty -> COD conversion — Confirmed exception pattern

A job may arrive as a manufacturer-warranty call but become customer-pay based on the field finding or manufacturer reimbursement rules. Whirlpool No Defect Found is a known operational example: the workflow must support collecting a customer service fee when the warranty claim will not pay the service visit. Exact manufacturer rules remain configurable/subject to verification rather than being hard-coded globally.

Capture:
- original warranty/manufacturer status
- conversion reason/disposition (for example No Defect Found or non-covered/environmental condition)
- manufacturer/case/reference number when applicable
- technician notes/evidence
- customer informed/approval state
- service fee due/collected state and payment reference where available
- conversion timestamp and technician

Behavior:
1. Do not erase the original warranty dispatch context.
2. Record a discrete Warranty -> COD conversion event/reason.
3. Require the applicable customer-pay/service-fee workflow before treating the visit as financially complete.
4. Preserve the field outcome separately from billing responsibility (for example, No Defect Found can be the technical outcome while COD is the payer/billing state).
5. Route unresolved payment/authorization or office-accounting changes to RouteDesk/office attention.
6. BlueFolder invoice/status write-back must be verified before FieldDesk assumes it can convert the external record automatically.

For every exception capture, where applicable:
- Service Request and Assignment
- exception reason
- arrival/exception/leave timestamps
- technician notes
- supporting photos
- office notified timestamp/state
- corrective action / prerequisite for return
- whether rescheduling is required
- whether a second technician/helper is required
- specialty equipment/tool required for a return visit
- for COD/out-of-warranty work, whether the staffing requirement makes an extra-man fee applicable

RouteDesk must surface unresolved exceptions in an attention queue and distinguish **needs reschedule**, **needs customer action/access correction**, and **needs staffing change**. FieldDesk should not force these visits into Completed or Need Parts simply to end the technician's assignment.

## FieldDesk Alpha 2 / near-term

### Today's Parts — Confirmed / planned

Add a first-class Today-screen parts readiness view across **all calls for the day**, not only inside each job.

- Show total expected parts for today's assignments.
- Identify/group each part by Service Request.
- Technician physically verifies the tote against one consolidated checklist.
- States: Verified, Missing, Mismatch/Possible Substitution.
- Mismatches are warnings, not hard stops; superseded/substitute part numbers are common.
- Today screen summarizes `Parts: Ready` or an issue count.
- Keep job-assigned parts distinct from truck stock.
- Barcode scanning is optional/later; tap-to-verify is sufficient initially.

### Truck stock — Confirmed / planned

- Quick FieldDesk reference for commonly carried parts.
- Stock should follow the technician operationally; spare/loaner vehicles are not assumed to carry stocked inventory.
- Allow Use From Truck Stock against a Service Request.
- Decrement stock and create replenishment demand through PartsDesk/shared inventory.
- Preserve transaction history and correction capability.
- Future lookup should help answer whether on-hand stock fits the appliance/model, not merely show counts.


### Barcode-enabled inventory handling — Future

Add barcode scanning only after receiving, returns, and available-quantity accounting are stable and verified.

- Give each physical inventory unit or traceable lot/allocation a permanent internal identifier.
- Encode the internal inventory identity on an ARCoM label; do not rely on a manufacturer part-number barcode as the unique physical identity.
- Preserve human-readable part number, Service Request/job context, and other useful label details alongside the barcode.
- Use scanning as a faster way to select the existing internal record for receiving, staging, issuing, tote verification, return check-in, later inspection/disposition, transfers, truck-stock use, and cycle counts.
- A returned item remains unavailable while Checked In and awaiting inspection; only a verified Restocked outcome restores availability.
- Keep barcode work behind the dependencies above so it extends the inventory model rather than becoming a separate inventory system.

---

# PartsDesk

## Core lifecycle — Confirmed

PartsDesk must support the operational life of a part:

Requested -> Ordered -> Received -> Assigned -> Staged -> Picked Up/Verified -> Used / Returned / DOA / Damaged / Held -> Claim/Return/Reconciliation

## Needs Parts queue — Confirmed concept

Structured FieldDesk requests should appear without office staff having to discover a Need Parts status and parse a billing-summary paragraph.

Show at minimum:
- Service Request
- model/context where available
- part number
- description
- quantity
- price when supplied
- field notes / Hold All Parts instruction

Exact office action flow is **Needs discovery**.

## Ordering and receiving — Confirmed requirements; office workflow needs discovery

Track:
- vendor/source
- order number
- tracking
- ETA
- invoice number
- ordered/received quantity
- unit cost
- receiving status

The current office/vendor-specific process must be learned from office staff before implementation details are locked.

## Inventory identity and invoice/lot traceability — Confirmed

Do **not** model a part number as the inventory record.

Keep separate concepts:
1. **Part/catalog item** — part number, description, manufacturer, substitutions/supersessions.
2. **Received inventory unit/lot** — source vendor, source invoice, actual received cost, receipt history/location.
3. **Service-request assignment** — which job currently needs/holds the inventory.

Multiple physical parts with the same part number may come from different invoices at different prices. Reassigning a part to another Service Request must never overwrite its original invoice/cost history.

For Samsung warranty work, preserve source invoice and actual purchase price through part use and claim submission so the supporting invoice/cost is available when the repair claim is submitted for payment.

## Staging and logistics — Confirmed concept

Track meaningful states/locations such as:
- received, not staged
- assigned to Service Request
- staged in technician tote
- dropped at storage unit
- held for return visit
- returned to storage/office

Current physical process:
- parts are commonly placed in technician totes for one or more upcoming days
- boxes are currently marked with Service Request numbers and vendor/source notes
- tech commonly drops the prior tote at the storage unit while picking up the next tote
- parts staff later collect it and return it to the office

## Returns / DOA / cores — Confirmed

- Field tech records Used / Unused / DOA / Damaged.
- Routine return only needs the tech to log that it was dropped; office receipt confirmation is not normally required.
- Core-charge items and exceptions need stronger traceability.
- Preserve vendor/source information for correct returns.
- Replace handwritten DOA box notes + ad-hoc messages with structured handoff where practical.

## Inventory and replenishment — Planned; ownership decision open

Required capabilities eventually include:
- office inventory
- storage locations
- technician/truck stock
- unused returns
- DOA inventory
- core tracking
- vendor returns
- minimum/replenishment thresholds

**Open architecture decision:** the previous roadmap explicitly said shared inventory ownership should not live inside PartsDesk. Current field-workflow discovery strongly favors PartsDesk as the *operational inventory surface*. Resolve whether the authoritative inventory model is shared Dataverse/Ops Hub with PartsDesk as its primary UI, versus PartsDesk-owned data. Do not create a second competing inventory system.

---

# RouteDesk

## Dispatch/admin stakeholder reconciliation — 2026-11-20

See [dispatch/admin reconciliation and first delivery slice](routedesk/dispatch-admin-reconciliation-2026-11-20.md) for the five new stakeholder categories (email/ticket intake and statuses; ZIP/territory/skills; synchronized map+board; parts/return visits; SMS/email/disclaimers), existing code and flow evidence, ownership boundaries, verified-versus-proposed status, and acceptance tests.

**Tracking:** [draft PR #12](https://github.com/ARCofMe/ops-hub-power-platform/pull/12) covers the interim queue filter and requirement traceability; [issue #13](https://github.com/ARCofMe/ops-hub-power-platform/issues/13) tracks centralized readiness and publish safety.

**Current source checkpoint:** `docs/routedesk/ui/navigation/DispatchQueueScreen.pa.yaml` supports a transitionally labeled BlueFolder waiting-parts filter; `docs/routedesk/ui/navigation/RoutePlanningScreen.pa.yaml` contains draft-and-publish assignment logic; `docs/routedesk/ui/dispatch-board/DispatchBoardScreen.pa.yaml` reads saved Assignments and FieldDesk Visits. These source files must not be assumed deployed/production-verified. Studio export, authoritative centralized readiness and publish overlap/concurrency safeguards remain immediate gates.

**Development order:** preserve/export tenant baseline -> test queue/single-tech publish -> central readiness/parts custody contract -> verified transactional, idempotent booking -> technician/ZIP/program skills and 2-tech -> map/route optimization -> email intake/communications and same-SR return actions. Customer Portal selections remain tentative until confirmed by RouteDesk. BlueFolder sync is migration-only and must include unscheduled SRs rather than depending solely on assignment-day import.

## Core responsibility — Confirmed

RouteDesk coordinates **who goes where and when, and what needs dispatch attention**. It consumes FieldDesk and PartsDesk/shared state rather than duplicating those systems.

## Day board — In progress (source prototype; tenant verification outstanding)

Show technicians and their day's calls with:
- AM / PM / All-Day windows
- customer/location context
- appliance/job context
- current field status
- parts readiness
- dispatch exceptions

## Assignment and scheduling — In progress (draft/publish source; safety validation outstanding)

- Assign/reassign technicians.
- Reorder stops.
- Handle unassigned work.
- Support two-technician jobs.
- Future technician skill/authorization matching.

## Live field state — Planned

Consume FieldDesk progress such as:
- En Route
- On Site
- Completed
- Need Parts
- running late / may miss window

Do not require continuous GPS tracking merely to know workflow state.

## Exception management — Planned

Surface jobs requiring dispatch attention:
- may miss service window
- customer unavailable
- missing/mismatched morning part
- previous call running long
- vehicle breakdown
- Need Parts
- needs reschedule

For late-running calls, default workflow can be technician -> office notification -> office contacts customer when the tech is tied up, while retaining an option for the tech to contact/trigger communication directly.

## Route efficiency — Confirmed / high priority

RouteDesk must evaluate the **whole day**, not merely whether each appointment individually fits an AM/PM window.

Requirements:
- identify obvious geographic backtracking
- identify separated tight clusters, including calls on the same street/area
- minimize unnecessary drive time after honoring hard customer commitments
- respect two-tech requirements
- eventually include technician skill/authorization fit and parts readiness
- show actionable warnings before full automatic optimization is attempted

Initial priority:
1. honor customer commitments/windows
2. satisfy hard staffing/skill constraints
3. avoid backtracking and cluster nearby calls
4. optimize drive time/capacity

A schedule that repeatedly sends a technician between the same towns is not considered a good route merely because every call fits its appointment window.

## Parts readiness — Confirmed integration requirement

RouteDesk should consume readiness from PartsDesk/shared inventory so dispatch does not schedule a return repair as ready when required parts are still outstanding.

---

# Customer Portal / Scheduling

## Status — Future, architecture requirement confirmed

Customers should eventually be able to request tentative appointment days/windows. Customer preference must **feed RouteDesk**, not bypass it.

The portal must not promise a final appointment solely because a calendar slot appears open.

Future scheduling should consider:
- customer-requested dates/windows
- technician availability
- service territory/geography
- route efficiency and existing geographic clusters
- two-technician requirements
- future skill/authorization matching
- parts readiness for return visits
- capacity and existing commitments

## Preferred scheduling interaction

1. System offers the customer **feasible tentative choices**, ideally biased toward dates/windows that fit existing route geography/capacity.
2. Customer selects preferred option(s).
3. Request enters RouteDesk.
4. RouteDesk/dispatcher confirms or adjusts.
5. Customer receives the confirmed appointment/window.

This prevents customer self-scheduling from creating inefficient zig-zag routes while still giving customers useful choice.

A later optimization may rank customer-visible choices by routing value—for example, preferring a Scarborough PM option on a day when that technician already has nearby Scarborough work—without exposing internal routing details to the customer.

---

# Cross-product operational rules

- BlueFolder remains the current business system of record during migration; do not claim write-back capabilities until verified.
- Existing BlueFolder statuses should be mapped where practical rather than creating duplicate semantic statuses.
- FieldDesk records field facts and technician execution.
- RouteDesk owns dispatch sequence; FieldDesk should consume route order rather than calculate an independent competing route.
- PartsDesk is the operational parts surface; authoritative inventory ownership remains an explicit architecture decision.
- Customer Portal requests preferences; RouteDesk confirms the operational schedule.
- Shared workflow/attention state belongs in Dataverse/Ops Hub rather than being duplicated across apps.
- Preserve appointment windows independently of route order.
- Favor incremental, reversible migration over a big-bang cutover.

---

# Discovery backlog

These questions require office/vendor/API input rather than field-tech assumptions:

- Exact office workflow after a FieldDesk Need Parts request appears.
- Which staff place orders, receive shipments, stage parts, process returns, and what permissions each role needs after the current parts-manager transition.
- Where supplier, order, ETA, tracking, invoice, and price are currently recorded and which pieces must remain in BlueFolder during migration.
- Exact Samsung claim-submission fields and timing for invoice/cost evidence.
- BlueFolder write endpoints/capabilities for statuses, notes/billing summary, parts, timestamps, and photos.
- RouteDesk office-side dispatch rules beyond field-observed requirements.
- Customer portal confirmation/cancellation/reschedule policies.
- Final shared-inventory ownership boundary.

---

# Delivery sequence

## Now — FieldDesk Alpha 1
1. Assignment -> Service Request.
2. Visit lifecycle.
3. Structured write-up.
4. Parts + photos.
5. Customer completion/signature.
6. BlueFolder write-back validation.
7. Run several real calls end-to-end.

## Next — FieldDesk operational hardening
- Today's Parts consolidated verification.
- Truck-stock visibility/use/replenishment handoff.
- Exception handling and field usability refinement.

## Then — PartsDesk discovery + thin vertical slice
- Needs Parts queue.
- Ordering/receiving model.
- Invoice/lot traceability.
- Assignment/staging/return flow.
- Resolve shared inventory ownership.

## Then — RouteDesk thin vertical slice
- Day board.
- Assignment/reordering.
- Field status + exception visibility.
- Parts-readiness visibility.
- Route backtracking/cluster warnings before advanced automatic optimization.

## Future — Customer scheduling portal
- Capacity/feasibility service.
- Route-aware tentative choices.
- Customer preference request.
- RouteDesk confirmation.
- Notifications/reminders.

## Long-term — BlueFolder retirement
- Required historical data migrated or retained accessibly.
- No critical workflow requires BlueFolder.
- ARCoM owns intake, scheduling, dispatch, execution, parts/inventory coordination, closeout, and follow-up.
- Reconciliation/fallback period completed.
- BlueFolder integration can be disabled without operational loss.
