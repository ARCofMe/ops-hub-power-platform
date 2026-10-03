# Workflow Baseline

This document captures the proven user workflows to preserve while simplifying the implementation.

## FieldDesk — technician

Primary path:

1. Open Today.
2. Load the technician's assigned work.
3. Order work by service-window logic.
4. Highlight the earliest incomplete/appropriate active stop.
5. Open Job Detail.
6. Review customer, location, equipment, SR, appointment, and work context.
7. Capture structured notes.
8. Capture required photos.
9. Create a parts/exception handoff when needed.
10. Complete closeout only when required evidence and outcome information are present.

Closeout currently includes work summary, labor type, elapsed time, signer name/signature, and final outcome. Power Platform implementation must map each element deliberately rather than copying the old form.

## RouteDesk — dispatch/service management

Core workspaces to preserve conceptually:

- Board: technician load and assignment visibility.
- Triage: new/missing-info/parts-first/diagnostic-first/quote-before-schedule decisions.
- Attention: ownership, acknowledge, snooze/reopen, and history.
- Service Request: customer/timeline/work/photo/SMS context.
- Routes: sequencing, validation, route preview/simulation.
- Intake: external/spreadsheet intake analysis and import.

These do not all need to become separate Power Apps screens. Model-driven views, forms, dashboards, business process logic, and custom pages should be used according to the task.

## PartsDesk — parts operations

Core workflow:

1. Surface parts-active cases.
2. Establish ownership.
3. Track individual requests/items.
4. Record ordered state.
5. Record ETA/tracking.
6. Record receipt.
7. Mark readiness.
8. Hand back to dispatch/technician workflow.

BlueFolder SR status context must remain visible so internal parts state is not mistaken for the overall SR state.

## Cross-role rule

A service request should have one understandable operational story from intake through repair completion and follow-up. Each app should show only the actions/context needed by that role while sharing the same underlying workflow state.
