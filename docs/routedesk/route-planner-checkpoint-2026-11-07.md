# RouteDesk route planner — Studio checkpoint (2026-11-07)

**Evidence:** User-confirmed Power Apps Studio paste/import, tab interactions, and screenshot of live Dataverse service requests. **Not** a tenant export, deployable solution, or verified source snapshot. No production BlueFolder writes.

## Working in Studio
- `RoutePlanningScreen` v4 desktop canvas prototype pasted successfully. Four working tabs: Daily Routes, Territories, Zones & Techs, Capacity. Left selection drives right-hand detail.
- `galPlannerMainList.Items` uses a `ForAll(Filter('Service Requests', ...))` projection for Routes and static `Table` records for other tabs. Screenshot shows real request numbers and statuses (including Waiting Parts / Check Tracking); other tabs remain demo content.
- Current route branch filters BlueFolder Status != Scheduled and != Closed, so **visible backlog is not schedulable inventory**. The screen performs no route assignment, stop sequencing, optimization, publishing, or write-back.
- Prior `Switch` / `ShowColumns` experiments failed with formula/schema errors; working `ForAll` is temporary and nondelegable, and its full-record `RequestRecord` column needs validation for future route assignment.
- Working paYAML clipboard pattern: top-level list of controls; `Label@2.5.1`, `Gallery@2.15.0` with `BrowseLayout_Vertical_ThreeTextVariant_ver5.0`, `Classic/Button@2.2.0`. Earlier complete-file variants failed PA1001; generic YAML parsing does not establish Power Apps compatibility. No exact Studio export captured; **do not label reconstructed YAML authoritative**.
- DispatchQueueScreen triage/readiness work observed: create blockers, resolve with notes, history display; confirmed three resolved records for SR 103753 (including test records), and safeguards warn for already-scheduled and unresolved-blocker requests. The Ready to Schedule success path on an eligible unscheduled request remains unverified.

## Scheduling decisions
- **Territories** = broad company geographic coverage; **zones** = smaller service areas; **technician-zone assignments** = many-to-many primary, backup, temporary coverage with effective dates.
- Preferred days are soft scheduling guidance (example Rockland vicinity Friday, Lewiston/Auburn and Augusta Monday/Wednesday), **not fixed constraints**. Actual boundaries, ZIP/town mapping and technicians are not yet captured.
- Optimize for prompt first diagnostic visits / reducing undiagnosed backlog while grouping nearby stops; account for travel, appointment windows, skills, parts readiness, capacity, and dispatcher overrides.
- Customer portal should offer **tentative** feasible dates; dispatch confirms. Do not treat preferred zone days as a customer-facing availability guarantee.
- Separate request visibility, scheduling eligibility, appointment confirmation, technician assignment, and daily route sequence.

## Next build sequence
1. Preserve/export current Studio screen and working formulas; capture a real paYAML snapshot and solution export, compare against repo before source-control claims.
2. Add Daily Routes filter: Ready to Schedule / Needs Attention / All Unscheduled; show blocker/readiness and first-visit vs return-visit classification. Maintain a single authoritative eligibility rule (no bypass by gallery filter).
3. Inventory live Dataverse schema before adding Territory, Zone, Zone Coverage, Technician Zone Assignment, preferred service-day, Route Plan and Route Stop entities; reuse existing Assignments and Technicians.
4. Implement date/tech selection and draft route stops with no BlueFolder mutation; then capacity, travel estimates, route preview and FieldDesk publish with permissions/audit.
5. Implement customer tentative-date eligibility against confirmed availability, not simply territory weekdays.

## Verification / known gaps
- Verified: full screen paste, four tabs, Dataverse backlog rendered and selected item details.
- Not verified: saved/published app, exported screen source, Dataverse route tables, scheduling mutation, geocoding/geofences, map route, portal, performance/delegation, production readiness.
- Screenshots and chat formulas are implementation evidence but **not a replacement for tenant exports**.
- BlueFolder is authoritative operationally during migration; Dataverse/OpsHub is the intended future canonical platform (see `docs/routedesk/foundation-architecture-2026-11-04.md`).

## Studio follow-up — readiness filters and request detail (2026-11-07)

This section supersedes the earlier description of direct gallery evaluation. Evidence is user confirmation and screenshots in the follow-up chat; no fresh tenant export or exact complete screen snapshot was captured.

### Implemented and observed
- Added classic dropdown `drpPlannerReadiness`: Ready to Schedule / Needs Attention / All Unscheduled.
- Moved the existing request projection into `colPlannerRequests`, loaded by `RoutePlanningScreen.OnVisible`. Gallery filters the collection locally; other tabs retain static demo content.
- Collection records contain Title, Detail, RequestRecord and IsPlannerReady. Backlog excludes BlueFolder Scheduled and Closed. Ready requires no Open/In Progress Readiness Blockers, BlueFolder status other than Waiting Parts, completed Triage Status, and Dispatch Stage Ready to Schedule. Needs Attention is the complement within the loaded backlog.
- Blocker lookup uses Service Request.Service Request Number and choices `'Blocker Status (Readiness Blockers)'.Open` / `'In Progress'`. Request choices use `'Triage Status (Service Requests)'.Complete` and `'Dispatch Stage (Service Requests)'.'Ready to Schedule'`.
- OnVisible uses varPlannerLoading with IfError; corrected a syntax error using a complete formula. User confirmed it worked. Initial load remains slow due to per-request blocker queries.
- Added DispatchQueueScreen navigation button to RoutePlanningScreen and a planner Refresh Requests button. Refresh reloads Service Requests and Readiness Blockers before rebuilding the collection; user confirmed it worked. Dropdown and refresh button disable while loading.
- Selected detail resolves RequestRecord through `LookUp(colPlannerRequests, Title = galPlannerMainList.Selected.Title).RequestRecord`; direct gallery Selected.RequestRecord was not recognized with mixed tab schemas.
- Detail displays Customer Name, full Service Address, readiness reason, BlueFolder Status, Triage Status and Dispatch Stage. AutoHeight enabled; instruction labels positioned below detail.
- Screenshot confirms a request with Waiting Parts, Triage In Progress and Dispatch Ready to Schedule displays Needs attention: waiting parts. Explicit disappearance from the Ready filter was requested but not separately confirmed.
- Dispatch gallery is `galServiceRequests`. Its supplied Ready to Schedule filter checks stage, triage and BlueFolder Waiting Parts/Scheduled/Closed, but does NOT check unresolved Readiness Blockers. Alignment remains pending.
- No route assignment, route persistence, BlueFolder mutation or appointment publishing was added.

### Visit history discovery and next work
- User confirmed visit classification currently relies on notes and visit history.
- Existing repository contracts: `docs/fielddesk/data-contract.md` documents Visits with Assignment, Service Request, Visit Status, Arrival Time, Departure Time, Visit Number and Return Visit Required; Assignments owns appointment times and Visit Outcome.
- `docs/fielddesk-exceptions-service-history-checkpoint-2026-10-29.md` documents Technician Notes linked to Service Request and Assignment and a verified ServiceHistoryScreen notes filter.
- `docs/fielddesk-assignment-trip-numbering.md` records assignment-based TRIP N, which is distinct from completed visits or diagnostic classification. Historical import gaps were observed; absent Dataverse visits do not prove a first visit. No-show exceptions should not count as completed service.
- Do not add another visit-history table. Next inspect existing Visits and related notes for the selected request, then define classification with dispatcher review. No visit-classification formula has yet been implemented or validated in RouteDesk.

### Remaining limits
- Collection loading still uses nondelegable ForAll and repeated blocker queries. Data-row limits may omit requests; local filtering improves responsiveness without proving complete inventory.
- Eligibility logic is duplicated rather than centralized. Action-time authoritative checks and queue alignment remain required before operational scheduling.
- First/return classification, shared eligibility, live route-schema inventory, draft route stops, date/technician selection and durable route publishing remain unfinished.
- Changes are documented Studio observations and supplied formulas, not an exported or deployable Canvas solution. Saved/published app state remains unverified.

## Studio follow-up — Visits history test (2026-11-07)
- User added existing Visits data source to RouteDesk and created galPlannerVisits. Gallery filters Visits by Service Request.Service Request Number captured as a scalar from galPlannerMainList.Selected.Title, sorted by Arrival Time descending.
- Row label displays Visit Number, Visit Status, Arrival Time and Departure Time. Default gallery controls initially overlapped the custom label; removal was instructed.
- A temporary hard-coded query for test SR 103745 returned Visit 2 and Visit 1, both Completed, with arrival/departure timestamps on October 31. Screenshot confirms data retrieval and row rendering.
- Selection-based query was then supplied for restoration. Subsequent screenshot with SR 103557 selected shows no visit rows, consistent with no matching history; exact final Studio formula was not exported.
- An empty-history message is the next UI change; not yet confirmed implemented. No automated first/return or diagnostic classification has been added. Absence of imported visits is not proof of a first visit, and Completed visit status is not proof of completed diagnosis.

- Follow-up screenshot confirms `lblPlannerNoVisits` displays the empty-history message for selected SR 103557: no recorded Dataverse visit history; visit type needs review. Empty-state UI is now observed, superseding the pending UI note above.

## Studio follow-up — Dispatch Queue readiness alignment (2026-11-07)
- Supplied complete galServiceRequests.Items replacement retains existing search and All Requests / Scheduled / Needs Action branches, adding an IsEmpty(Filter('Readiness Blockers', ...)) check to Ready to Schedule.
- Related blockers match Service Request Number captured as srNumber; Open and In Progress exclude the request. Existing Ready stage, completed triage and BlueFolder Waiting Parts/Scheduled/Closed exclusions retained.
- User confirmed the result as correct after the paste/test instruction. No detailed test matrix or delegation-warning screenshot was supplied.
- This supersedes the earlier pending queue filter alignment note. Rules now match in intent, but remain duplicated; no centralized authoritative eligibility implementation or action-time route assignment validation exists.
- Related-table filtering may introduce delegation and performance limits. Full inventory completeness, production-scale behavior, and saved/published/exported app state remain unverified. Needs Action retains its broad unscheduled-backlog behavior.

## Studio follow-up — session draft route controls (2026-11-07)
- Technicians source connected; combo cmbPlannerTechnician uses Technician Name (arcom_technicianname), single selection. Screenshot confirms David Durost selected; date picker dpPlannerRouteDate shows November 7, 2026.
- Supplied btnPlannerAddStop.OnSelect refreshes Service Requests and Readiness Blockers, checks missing selections, duplicate request, current status/triage/dispatch eligibility and unresolved blockers, then Collects into colPlannerDraftStops. Fields: StopOrder, RequestNumber, CustomerName, ServiceAddress, RequestRecord, TechnicianRecord, RouteDate. Formula remains duplicated eligibility logic, subject to related-query limits.
- Date and technician DisplayMode formulas lock selection when draft count > 0. No successful add or locking test has been observed: screenshot shows Ready to Schedule list empty and Draft route: 0 stops.
- Screenshot confirms Add to Draft Route button, draft count label and Clear Draft button present. Clear formula supplied: Clear(colPlannerDraftStops). Clear behavior and blocked-add test have not been separately confirmed.
- No Dataverse draft route records, appointment writes, technician coverage/availability checks, route optimization or BlueFolder mutation added. Technician selection is manual; it does not establish eligibility or availability.
- Next supplied work: display session draft stop list and empty state. This UI has not yet been implemented/verified.

## Studio follow-up — draft stop display (2026-11-07)
- Latest screenshot confirms Your Draft Route heading, Draft route: 0 stops, Clear Draft, and empty message positioned together below selected-request detail; David Durost remains selected.
- Supplied galPlannerDraftStops.Items sorts colPlannerDraftStops by StopOrder ascending; row label displays StopOrder, RequestNumber, CustomerName and ServiceAddress. No populated row has yet been observed.
- Corrected property placement errors: gallery Width references lblPlannerDraftHeading.Width; outside empty label Width references galPlannerDraftStops.Width; only the row label uses Parent.TemplateWidth. Outside empty label OnSelect set to false to avoid Select(Parent) error.
- Empty message Y follows galPlannerDraftStops.Y. Visit gallery Height was instructed to stop before draft heading; populated history/draft coexistence remains unverified.
- Ready to Schedule list is empty in the screenshot. Successful add, duplicate prevention, selector lock/unlock and blocked-add paths remain unverified. Next test no-selection and known Waiting Parts rejection without altering service request status.

## Studio follow-up — draft rejection tests and overlap fix (2026-11-07)
- Screenshot verifies Add to Draft Route with no selection shows "Select a service request first."
- Subsequent screenshot verifies selected SR 103557 (Waiting Parts, Triage In Progress, Dispatch Ready to Schedule) is rejected with "This request is not ready to schedule."; draft count remains 0. This verifies the combined status/triage rejection path, not an isolated unresolved-blocker test.
- Expanded detail initially overlapped draft section. Supplied draft heading Y = Max(490, lblPlannerSelectedDetail.Y + lblPlannerSelectedDetail.Height + 140); draft count and Clear Draft follow heading Y, stop gallery follows heading + 36, empty label follows gallery Y. Latest screenshot shows separated request detail, empty visit history, and draft section.
- Successful eligible add, populated stop rendering, duplicate prevention, date/technician locking, Clear Draft unlock, isolated blocker rejection, and production-scale completeness remain unverified. No eligible requests currently visible in Ready filter; this alone does not establish tenant-wide absence because collection loading is nondelegable.
