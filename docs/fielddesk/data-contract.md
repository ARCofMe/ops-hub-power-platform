# FieldDesk Dataverse contract

Legend: **Verified** means confirmed through Studio formula, tenant screenshot or test. **Pending** means not confirmed in live metadata.

| Table | Relevant fields | Ownership/notes |
|---|---|---|
| Assignments | Assignment, Service Request, Appointment Start, Appointment End, Visit Outcome, Completed | Scheduled work; actual timestamps should be on Visits |
| Visits | Assignment, Service Request, Visit Status, Arrival Time, Departure Time, Visit Number, Return Visit Required | Actual technician visit |
| Service Materials | Service Material, Service Request, Part Number, Description, Quantity | Part on service request; may be synced from BlueFolder |
| Part Dispositions | Service Material, Assignment, Service Request, Technician, Disposition, Reason, Replacement Required, Disposition Date | Technician Used/Not Used/DOA |
| Part Requests | Assignment, Service Request, Source Material, Source Disposition, Request Reason, Request Status | Header; status is not the same as line status |
| Part Request Lines | Part Request (lookup), Part Number, Description, Quantity (whole number), Vendor, Notes, Part Status | Individual requested item |

## Choice contract
- **Verified in formulas:** Part Requests.Request Status has Requested and Cancelled. Other states are referenced in earlier notes, but not independently validated here.
- **Verified in formula:** Part Requests.Request Reason includes DOA Replacement.
- **Verified in tenant UI (2026-11-01):** Part Request Lines.Part Status choices are Requested, Approved, Ordered, Backordered, Received, Cancelled.
- **Chosen readiness contract:** FieldDesk treats `Received` as the initial readiness signal for controlled testing. This does not independently establish allocation to a particular technician/visit. Numeric option values have not been inspected.
- **Pending:** whether part-line status alone is sufficient to prove physical allocation to a particular technician/visit.

## Required implementation check
Readiness label is confirmed as `Received`. Next verify how a received request line maps to the correct technician-available Service Material and return assignment; do not enable disposition of unrelated parts. Numeric choice values remain unverified.

## Data migration
BlueFolder IDs are integration metadata and should not be required for native OpsHub record creation. Verify each column's actual requiredness and dependencies before schema changes.

## 2026-11-01 schema checkpoint
User confirmed creation and publication of an optional `Service Material` lookup on `Part Request Lines`, related to `Service Materials`. This is a tenant-side change; solution export and source-control synchronization are pending. The lookup enables explicit mapping but does not itself create a Service Material or populate the lookup. Verify the lookup in a test line before using it in FieldDesk.
