# Workflow Baseline

This document defines the operational story the ARCoM platform should support. BlueFolder currently supplies part of this lifecycle, but the workflow must remain valid after BlueFolder retirement.

## End-to-end service lifecycle

1. Customer/office intake creates or identifies the customer, location, equipment, and service need.
2. Scheduling determines valid availability from capacity, service area, skills, appointment windows, and routing constraints.
3. An appointment/service request is created and the customer receives confirmation/reminders.
4. RouteDesk assigns and sequences work, respecting appointment windows and dispatcher overrides.
5. FieldDesk consumes the dispatched order and guides technician execution.
6. Technician diagnosis either proceeds to completion or creates a parts/exception handoff.
7. PartsDesk manages request/order/ETA/receipt/readiness workflow while shared Inventory provides stock/reservation/transfer information.
8. RouteDesk reschedules/dispatches return work when required.
9. FieldDesk completes repair/closeout with required evidence.
10. Customer follow-up, billing/reporting, and operational automation complete the lifecycle.

Every role should see one coherent service story backed by shared records rather than app-specific copies.

## FieldDesk — technician

Primary path:

1. Open Today.
2. Load the technician's assigned/dispatched work.
3. Display RouteDesk's route order while preserving appointment-window information.
4. Open Job Detail.
5. Review customer, location, equipment, SR, appointment, and work context.
6. Capture structured notes.
7. Capture required photos.
8. Check shared inventory when diagnosis/quoting requires parts.
9. Consume/reserve an available part or create a parts request/exception handoff.
10. Complete closeout only when required evidence and outcome information are present.

Closeout should deliberately model work summary, labor/time, evidence, signer/signature where required, outcome, parts consumed, and follow-up state.

## RouteDesk — dispatch/service management

Core responsibilities:

- Capacity and calendar visibility.
- New-call triage and scheduling.
- Technician assignment.
- Address-aware route planning and sequencing.
- Appointment-window and route feasibility.
- Manual route override/reorder.
- Attention/exceptions and ownership.
- Service-request workspace and operational timeline.
- Return-trip scheduling after parts readiness.
- Intake/import while external sources still exist.

RouteDesk writes the dispatched route/sequence that FieldDesk consumes.

## PartsDesk — parts operations

Core workflow:

1. Receive a structured parts request from a job/technician/office workflow.
2. Check shared Inventory and existing reservations/on-order quantities.
3. Establish ownership.
4. Reserve/transfer stock when available, otherwise order.
5. Track ETA/tracking.
6. Receive and reconcile the item.
7. Record DOA/damaged/not-used/return disposition when applicable.
8. Mark the job/request ready.
9. Hand readiness back to RouteDesk/FieldDesk.

PartsDesk is the parts workflow UI; Inventory is the shared stock domain.

## Customer scheduling

Long-term web scheduling should expose only feasible availability. It should not simply display every visually empty calendar slot.

Availability should progressively account for:

- service territory/address,
- technician working availability,
- skills/brand/service constraints,
- existing appointments,
- appointment windows,
- expected workload/duration,
- route feasibility,
- company capacity policies.

Early versions may use simpler capacity rules, but the data model/API boundary should allow these constraints to become more sophisticated without replacing the booking workflow.

## BlueFolder coexistence

During migration, BlueFolder records are synchronized into Dataverse with stable external IDs. Synchronization must be idempotent and must distinguish externally owned fields from ARCoM-owned workflow state.

As ARCoM begins creating records itself, ownership moves domain-by-domain rather than through one all-at-once cutover.

## Cross-role rule

A service request must have one understandable operational story from intake through repair completion and follow-up. Each app exposes only the actions/context required by that role while sharing the same underlying platform state.
