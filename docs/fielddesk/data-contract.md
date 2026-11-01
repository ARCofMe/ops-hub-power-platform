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
- **Verified in UI:** Part Request Lines.Part Status includes Requested.
- **Pending:** exact Part Request Lines.Part Status value signifying technician-ready/received. Do not assume spelling or numeric choice value.
- **Pending:** whether part-line status alone is sufficient to prove physical allocation to a particular technician/visit.

## Required implementation check
Open Dataverse > Tables > Part Request Lines > Columns > Part Status > choice definition. Record the full set of labels and numeric values here. Then identify the one readiness label, and separately verify allocation/Service Material mapping before enabling technician disposition.

## Data migration
BlueFolder IDs are integration metadata and should not be required for native OpsHub record creation. Verify each column's actual requiredness and dependencies before schema changes.
