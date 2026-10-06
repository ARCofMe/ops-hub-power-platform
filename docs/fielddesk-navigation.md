# FieldDesk Navigation and Technician Workflow

## Purpose

FieldDesk is the technician execution surface for ARCoM's field service platform.

The app should feel like a guided job workflow, not a collection of unrelated screens. A technician should normally open FieldDesk, see the dispatched work for the day, open the current stop, perform the work, and close or hand off the job without hunting through the application.

RouteDesk owns dispatch and route sequencing. FieldDesk consumes that dispatched order.

## UX principles

1. **Today is home.** The technician should land on today's dispatched work.
2. **The job is the center of the app.** Notes, photos, parts, time, exceptions, and closeout are actions within a job.
3. **Keep navigation shallow.** Routine calls should require very little top-level navigation.
4. **Show the next useful action.** Job state should determine which actions are emphasized.
5. **Do not expose every capability all the time.** Rare/admin actions belong under secondary navigation.
6. **Preserve appointment constraints.** Route order and appointment windows are separate concepts and both must remain visible.
7. **Design for tablets and field conditions.** Large targets, readable hierarchy, minimal typing, and low-connectivity behavior matter.
8. **Do not couple navigation to BlueFolder.** External-system identifiers are integration details, not user-facing navigation concepts.

## Navigation model

```text
FIELD DESK
|
+-- TODAY  [default/home]
|   |
|   +-- dispatched stops in RouteDesk order
|   +-- date navigation
|   +-- stop status / attention indicators
|   |
|   +-- tap stop
|       |
|       v
|     JOB
|       |
|       +-- Overview
|       |   +-- customer
|       |   +-- address / navigation
|       |   +-- appointment window
|       |   +-- appliance/equipment
|       |   +-- complaint
|       |   +-- relevant history
|       |
|       +-- Work
|       |   +-- diagnosis / notes
|       |   +-- photos
|       |   +-- time/activity
|       |
|       +-- Parts
|       |   +-- live inventory lookup
|       |   +-- consume/reserve part
|       |   +-- request part
|       |   +-- DOA / damaged / not used
|       |
|       +-- Exceptions
|       |   +-- customer unavailable
|       |   +-- cannot access
|       |   +-- reschedule
|       |   +-- quote/authorization needed
|       |   +-- other attention handoff
|       |
|       +-- Finish Job
|           +-- outcome
|           +-- work performed
|           +-- parts consumed
|           +-- required evidence/photos
|           +-- signature when required
|           +-- complete / needs parts / follow-up
|
+-- WORK  [secondary]
|   +-- Today
|   +-- Upcoming
|   +-- Recently completed
|
+-- MORE  [secondary/occasional]
    +-- Parts requests
    +-- Van inventory
    +-- Messages / attention
    +-- Sync status
    +-- Settings
```

This is the product navigation model. Individual Power Apps screens may remain separate implementation objects when that is simpler or more reliable, but they should still feel like one continuous job workflow to the technician.

## Technician happy path

```text
Launch FieldDesk
      |
      v
Today's dispatched route
      |
      v
Open current stop
      |
      v
Review customer + appliance + complaint
      |
      v
Travel / Arrive
      |
      v
Diagnose and perform work
      |
      +--------------------+
      |                    |
      v                    v
Repair complete        Part / follow-up required
      |                    |
      v                    v
Evidence/notes         Check inventory
      |                    |
      v               +----+----------------+
Finish Job             |                     |
      |                 v                     v
      v            Part available        Part unavailable
Complete            reserve/use          request/order
                                             |
                                             v
                                       PartsDesk handoff
                                             |
                                             v
                                      readiness/reschedule
```

## Job lifecycle

The exact Dataverse status model still needs to be finalized, but FieldDesk should be designed around these user-facing phases:

1. **Scheduled / Before arrival** — job context, route position, appointment constraints, navigation/contact actions.
2. **On site** — arrival/work state and job information become primary.
3. **Diagnosing / Working** — notes, photos, inventory lookup, parts, and technical work.
4. **Needs parts / Follow-up** — structured handoff to PartsDesk/RouteDesk without pretending the service request is finished.
5. **Ready to close** — validate required evidence and outcome information.
6. **Completed** — read-focused summary; routine editing should end.
7. **Exception** — access/customer/reschedule/authorization or other condition requiring attention.

These phases should drive available/emphasized actions instead of placing every possible action on every screen.

## Today screen

Today is the default landing screen.

It should eventually show:

- route position,
- appointment start/end/window,
- customer,
- service address,
- appliance/equipment summary,
- complaint,
- job/stop state,
- exception/attention indicator where applicable.

### Ordering

RouteDesk is authoritative for dispatched route order.

FieldDesk should sort by the dispatched `Route Order` when populated. Appointment start/window remains visible and is used for constraint awareness, but FieldDesk should not independently optimize the route.

During migration, a sensible fallback ordering may be required for assignments that do not yet have Route Order. That fallback must not be mistaken for a dispatched route.

## Job screen

The Job experience should provide the technician with enough context and actions to complete the call without returning to top-level navigation.

The primary job experience should group information by technician intent rather than by Dataverse table.

### Overview

Customer, location, appointment, appliance/equipment, complaint, service-request context, relevant history, and contact/navigation actions.

### Work

Diagnosis, notes, photos, time/activity, required evidence, and work performed.

### Parts

Parts used/consumed, live inventory lookup, reservation, request, replacement, and disposition actions.

### Finish

Outcome, required evidence validation, work summary, consumed parts, signature when required, and completion/follow-up state.

## Existing Power Apps screens

Current implementation includes screens such as:

- TodayScreen
- Job Detail
- Add Note
- Photos
- Capture Photo
- Parts
- DOA

These do not need to be collapsed into one physical Canvas App screen merely to satisfy this design.

Instead, navigation into Add Note, Photos, Capture Photo, Parts, and DOA should preserve the selected job and return naturally to the Job workflow. They are job actions, not peer top-level destinations.

## Parts and inventory boundary

FieldDesk should eventually be able to query shared inventory directly while diagnosing or quoting.

Examples:

- warehouse availability,
- technician/van stock,
- reserved quantity,
- on-order quantity,
- transfer availability.

FieldDesk can consume/reserve available inventory or create a Parts Request. PartsDesk manages the parts workflow. Inventory remains a shared platform domain.

## RouteDesk boundary

RouteDesk owns:

- technician assignment,
- dispatcher calendar/capacity,
- address-aware routing,
- appointment-window feasibility,
- route sequencing,
- manual route override,
- dispatch exceptions.

FieldDesk owns execution after dispatch.

Changes made in RouteDesk should flow through shared Dataverse records rather than requiring FieldDesk-specific route logic.

## Exception handling

Exceptions should be structured whenever practical. Examples include:

- customer unavailable,
- no access,
- wrong/insufficient information,
- authorization required,
- quote required,
- reschedule required,
- additional appliance/work discovered,
- part required,
- safety condition,
- escalation/dispatcher attention.

The technician should be able to record the exception quickly and create the appropriate handoff without deciding which back-office app owns the next step.

## Offline and sync behavior

FieldDesk is used in the field, so the navigation design must tolerate intermittent connectivity.

The final offline design is not yet proven. At minimum, the app should make sync state understandable and avoid silently losing technician work. Offline implementation and conflict behavior must be validated before production rollout.

## Current implementation checkpoint

As of the current prototype:

- TodayScreen reads real Assignment and Service Request data from Dataverse.
- technician identity is mapped to the BlueFolder technician ID during the migration phase.
- date navigation is working.
- flexible-height Today cards display appointment time, customer, address, appliance information, and complaint.
- real assignments/service requests for a workweek have been synchronized for testing.
- Today currently represents the day's calls; it is **not yet a true dispatched route** because Route Order is not yet populated.
- Route Order already exists on Assignment and is the intended RouteDesk -> FieldDesk handoff.

## Near-term FieldDesk sequence

1. Finish Today card visual/interaction cleanup.
2. Verify the existing Job Detail flow against this navigation model.
3. Reconnect RouteDesk routing/ordering to Dataverse Route Order.
4. Make Today consume Route Order with a deliberate fallback for undispatched work.
5. Review Add Note, Photos, Parts, and DOA as job actions rather than standalone navigation.
6. Define the minimum job-state/closeout model.
7. Validate a complete real-call happy path from Today through closeout/parts handoff.
8. Address offline/sync behavior before production use.

## Decision test for future UI changes

Before adding a FieldDesk screen, menu item, or persistent button, ask:

> Does a technician need to leave the current job or primary Today workflow to perform this task?

If no, it should normally be a job action rather than a new top-level destination.
