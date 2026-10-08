# Materials sync and FieldDesk dispositions — verified 2026-10-07

## Verified in the Power Platform development environment

- BlueFolder wrapper endpoint `GET /service-requests/{id}/materials` exposes `comment`, `partNumber`, `partDescription`, `billingStatus`, and existing material fields. Parsing uses the first line of the material comment for the part number and subsequent lines for the description. BlueFolder's generic `ITEMPURCHASE` item record is **not** the actual part identifier.
- PR #12 in `ARCofMe/bluefolder-api` was merged; connector test on service request **102915** returned three actual parts: DC93-00101U, DC92-03601D, 6602-001655.
- Power Automate's existing assignment sync now calls `GetServiceRequestMaterials`, parses its JSON, iterates materials, and looks up Dataverse `Service Materials` by `arcom_bluefoldermaterialid`. Existing rows are updated; missing rows created. A second sync produced **no duplicate material rows**.
- FieldDesk PartsScreen displays the actual part descriptions instead of the generic BlueFolder item ID.
- Used and Not Used actions upsert a `Part Dispositions` row keyed by the linked Service Material record, refresh disposition/request data, and display green/amber selected states. DOA is red when `Disposition = DOA / Damaged` and `Reason = DOA`.
- DOA form upserts the disposition and, when replacement is required, upserts a linked `Part Requests` record for the same material and DOA replacement reason. Repeated submission was tested: no duplicate disposition or request.
- Changing DOA to Used or Not Used cancels linked DOA replacement requests **only** while status is `Requested`. Both transitions were tested successfully. Ordered/Received/Resolved/Cancelled requests are not auto-cancelled.

## Relevant Power Apps data model and behavior

- Dataverse entity set: `arcom_servicematerials`; unique BlueFolder material identifier: `arcom_bluefoldermaterialid`.
- `Service Materials` store BF Material ID, BF Item ID, part number, description, quantity, billable flag, SR lookup, and last sync timestamp.
- `Part Dispositions` store material, SR, assignment, technician, disposition, reason, failure description, notes, replacement requirement, date.
- `Part Requests` store source material, source disposition, reason, request status, requested by, part details, and notes.
- Billable is BlueFolder billing metadata; it is **not** equivalent to physical part usage.
- Power Apps and Power Automate modifications above were made interactively in the development environment. This note documents observed results; it is **not** a solution export or a deployable snapshot of those latest formulas/flow definitions.

## Known issues / next session

1. Export/unpack the updated FieldDesk solution and Power Automate flow to source control, ensuring no credentials, connection secrets, or customer data are committed. Existing repository paYAML snapshots may be older than the live environment.
2. Define behavior for a **Cancelled** DOA replacement request when a technician marks the same material DOA again and requires a replacement. Current upsert may reuse a cancelled request without restoring the desired state explicitly.
3. Define PartsDesk review for Ordered/Received requests after a technician changes the disposition; do not silently cancel orders.
4. Improve part-number parsing for comments with a part number and description on one line; inspect representative real data before changing parsing.
5. Consider an audit trail and user-visible failure handling for disposition changes and request cancellations; ensure sync/lookup semantics remain reliable under concurrency.
6. Validate screen layout on Android tablets and finish the remaining damaged-part workflow.

## Reference

- BlueFolder wrapper: `ARCofMe/bluefolder-api`, merged PR #12, `https://github.com/ARCofMe/bluefolder-api/pull/12`.
