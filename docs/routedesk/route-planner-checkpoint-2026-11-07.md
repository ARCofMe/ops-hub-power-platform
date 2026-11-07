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
