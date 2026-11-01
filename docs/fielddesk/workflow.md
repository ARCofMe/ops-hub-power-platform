# FieldDesk workflow and responsibility

## Ownership
- RouteDesk: appointment scheduling, dispatch, route order, return visit scheduling.
- PartsDesk: ordering, receiving, part readiness, parts operations.
- FieldDesk: technician execution, arrival/departure, work evidence, dispositions, parts requests, visit outcome.
- OpsHub/Dataverse: intended long-term native system; BlueFolder is a transitional source/import integration, not a required identifier for native records.

## Assignment vs Visit
- Assignment: scheduled work and appointment window (Appointment Start/End), technician, outcome.
- Visit: actual Arrival Time and Departure Time, Visit Number, Visit Status, Return Visit Required.
- Do not write redundant Actual Start/End Time on Assignments. Existing columns require dependency review before deletion.
- One visit per assignment is enforced by current Start Visit formula; revisit multi-visit-per-assignment rules before changing.

## Visit completion
- Completed: disabled if an active, non-cancelled Part Request exists on the current assignment.
- Need Parts: requires an active Part Request on the current assignment.
- Cancelled requests remain in service-request history.
- Visit completion marks the visit Completed and assignment completed with an outcome; the Service Request remains open for office handling.
- Selecting Need Parts from VisitCompletion navigates to PartRequest; returning must preserve selection.

## Parts
- Show Part Requests across assignments for the same Service Request, with current/other trip indicators.
- Cancel action only for Requested requests on current assignment.
- Normal request form saves a Part Request header and one or more Part Request Lines.
- DOA saves Part Disposition, optionally replacement Part Request and corresponding line; retry lookup is scoped to material+assignment. Do not interpret this as proof of concurrency safety.
- PartsDesk sets readiness; FieldDesk reads the agreed line Part Status and offers Used/Not Used/DOA only when appropriate.
- Exact readiness choice and mapping from a ready line to a technician-available Service Material are unresolved.

## Future scope
Signatures, payment/authorization, photo compliance, offline safety and exception handling require their own acceptance tests before production.
