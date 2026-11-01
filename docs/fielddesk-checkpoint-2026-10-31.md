# FieldDesk checkpoint — 2026-10-31

Status: **Observed in Power Apps Studio/Dataverse; NOT an exported deployable snapshot.**

## Product authority decision
OpsHub/Dataverse is being developed as the eventual replacement for BlueFolder. BlueFolder IDs are optional legacy import references; new OpsHub records must work without BlueFolder. This supersedes the older README description of BlueFolder as the long-term system of record.

- Assignments own scheduled Appointment Start/End, technician, and visit outcome.
- Visits own actual Arrival/Departure, Visit Number, Visit Status, Return Visit Required.
- Actual Start Time and Actual End Time on Assignments are redundant; removed references from FieldDesk Start Visit OnSelect, Start button DisplayMode, visit-status label, and Save Visit OnSelect. No matching references remained in Studio formula search. Do not delete columns before checking flows/other apps.
- BlueFolder Assignment ID and BlueFolder Material ID should be optional; verify actual tenant schema settings before claiming migration complete.

## Verified FieldDesk workflow
- Trip 2 for SR #103745 completed with Need Parts; Visit arrival/departure and Visit Number 2 were confirmed.
- Active current-assignment part request blocks Completed; Need Parts requires an active request. Cancelled requests remain in history.
- Parts gallery displays requests across trips, marks current/other trip, and limits cancellation to requested records on the current assignment.
- DOA without replacement: disposition saved, no replacement requested.
- DOA with replacement: disposition, replacement Part Request, and one visible Part Request Line for PUMP-WATER quantity 1 (SR #103548). No duplicates observed in the displayed test records.
- DOAScreen Save OnSelect was updated in Studio to check required inputs, create/reuse DOA disposition scoped by material and assignment, create/reuse replacement request scoped by material and assignment, and create missing request line. Formula compiled and tested in Studio. Export/commit of this formula is **not verified**.
- Failure recovery, duplicate concurrent submissions, and full production readiness remain untested. A matching material+assignment is treated as a single DOA event; multiple independent failures need a more specific identity.

## PartsDesk / FieldDesk boundary
PartsDesk owns purchasing, receiving, and updating part readiness. FieldDesk should only check whether a Part Request Line has the designated available/ready Part Status and then allow technician disposition (Used, Not Used, DOA). Exact Dataverse choice value **not yet verified**; do not invent it or add redundant status systems. Do not automatically turn every requested line into a Service Material before readiness.

## Known technical debt and next work
1. Confirm exact Part Request Lines.Part Status choice value that means ready for technician.
2. Verify how a ready line is linked to or becomes an available Service Material without duplication; test on a return visit.
3. Replace FieldDesk Technician lookup dependence on BlueFolder User ID with native identity.
4. Remove or deprecate obsolete Assignment timestamps only after other app/flow dependency review.
5. Review duplicate Notes columns in Part Dispositions.
6. Improve tablet text sizing and disposition label placement after functional workflow.
7. Export the current Power Platform solution from the tenant, unpack, compare to checked-in `solutions/ARCOMOPSHUB` and `powerapps/fielddesk` snapshots, test, then commit. Studio is authoritative until that happens.

## Source-control policy
At each stable milestone, commit (a) observed/verified behavior, (b) architecture decisions, (c) outstanding risks, and (d) actual exported solution/source when available. Never represent reconstructed Power Fx as an authoritative tenant export. No secrets or production customer data in repo.
