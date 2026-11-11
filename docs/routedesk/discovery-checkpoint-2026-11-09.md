# RouteDesk discovery checkpoint — 2026-11-09

> **Status:** Requirements/design based on the November 9 technician discussion. **Not implemented**, not an exported Canvas app, and not evidence of live Dataverse schema. Supplements the [November 7 Studio checkpoint](route-planner-checkpoint-2026-11-07.md) and [foundation architecture](foundation-architecture-2026-11-04.md). The Power Platform repo is authoritative for the rebuild; legacy web repos are reference implementations.

## Intent and platform

- **Selected direction: desktop/tablet-friendly Canvas-first RouteDesk** with a restrained dark UI. This supersedes earlier *model-driven-first* proposal for RouteDesk's primary operator experience; model-driven admin views remain an option.
- Keep existing working `RoutePlanningScreen` v4 (Daily Routes, Territories, Zones & Techs, Capacity), `DispatchQueueScreen`, readiness filters and session draft route collection. **Do not replace or claim source control parity** until Studio exports are captured.
- Primary goals: first-time fix / timely diagnosis, realistic dispatch coverage, less backtracking and wasted mileage, low-friction changes during the workday; *not* mechanically filling every available minute.

## Confirmed field rules (discussion, not yet tenant-validated)

| Area | Operating rule |
|---|---|
| Geographic coverage | Named/lettered territories (A–Z and extensions); usually groups of **whole towns** and often ZIP-based today. Boundaries relatively stable; flexible daily tech coverage and effective-dated changes. Work spans ME, NH, VT, MA and a Texas service region. |
| Polygon mapping | Desired future ability to draw/label polygon territories on map, detect gaps/overlaps, find which territory contains geocoded address, and support manual exception. Town polygons as preferred starting geometry, with explicit split-town override only when necessary. |
| Coverage rotation | Techs can cover S/T/U one weekday and X/Y/Z another; vacation coverage planned ahead. Unexpected absences usually rescheduled, with optional Saturday or service-manager coverage; remote routes generally deferred until usual tech returns. Dispatch owns routine changes; manager handles especially sensitive/repeated company-caused delays. |
| Skill/specialty | Skills by brand/appliance and repair type, independent of geography. Sealed-system repairs require explicit specialist qualification and can anchor routes beyond normal territory; additional nearby work can be offered without assuming competence. Samsung SBB techs also handle sealed systems and Samsung smart TVs per discussion. |
| Samsung SBB | Each SBB tech has **their own Samsung territory**. Samsung jobs in that area generally go to that tech. Out-of-warranty Samsung jobs typically can use ordinary coverage, **except deep remote areas** (examples Madawaska/Patten in Northern Maine) where SBB tech is normally the practical coverage choice. Model this as manufacturer-program/remote override, not a single unconditional brand rule. |
| Technician origin/end | Variable per day: e.g. Lewiston storage-unit pickup then home, or start from home when next-day parts already received; future home-shipped parts possible. Shop not required as universal origin. Route start and end, parts pickup and paid clock-in/out are distinct. Typical clock-out is after last visit before drive home; extra storage work can extend paid day. |
| Route windows | AM **7–12**; PM described as **12–5** earlier, **1–5** later — **confirm exact official PM start**; all-day **8–4**. Customer preferences such as “after 3” are *soft* absent explicit confirmation. Customer-approved early arrival/window move is permissible; preserve original promise and consent event. Dispatch usually learns of tech-initiated moves through job notes, not an immediate call. |
| Expected duration | Ordinary visit ideally **30 min**, no more than ~**60 min**; sealed-system repair up to **3 hours**. Set configurable estimates and later refine with measured visit times; no rigid cutoff. |
| Daily workload | Roughly **6 standard calls/day**, variable with geography, travel, repair complexity and customer constraints. Tech works until assigned calls done, paid by day. Optimize route efficiency without interpreting freed time as consent for additional work. |
| Add-on jobs | Midday extras are relatively uncommon. Frequent examples: nearby post-repair callback and Lowe's diagnostic. Dispatcher consults tech (sometimes strongly expected), communicates the addition and considers overload; no silent auto-append. |
| Retailer deadline | **Lowe's closes tickets after reportedly 21 days from *retailer ticket creation***; may dispose of appliance, risking wasted return visit and lost repair. Reimbursement outcome **unverified**. Home Depot, Best Buy and other retailers should use *same configurable policy model*, **not assumed 21 days**. |

## Proposed entity/contracts — first reconcile actual Dataverse

Do not automatically create these names as physical tables; inspect current schema and reuse existing Service Requests, Assignments, Technicians, Visits, Readiness Blockers, Part Requests/Lines and stock tables.

- **Service location**: normalized address, verified lat/lon, geocode source/quality, time zone; keep raw/customer-submitted address.
- **Territory, zone and geometry version**: code/name, jurisdiction, GeoJSON polygon or town coverage set, effective-from/to, draft/published status, audit/edited-by, gap/overlap validation results. Reuse existing broad-territory/smaller-zone distinction.
- **Technician coverage**: technician, territory/zone, weekday or effective dates, primary/backup, temporary override, absence/availability and remote/no-backup flag.
- **Qualifications**: tech + brand, appliance category, specific skill (sealed-system / TV etc.), status and optional expiry. Manufacturer **program coverage** separately links Samsung SBB to assigned technician and coverage geometry, with OOW and remote exceptions.
- **Daily route plan/stops**: date/time zone, tech, default vs confirmed start and end points, optional pickup stops, sequence, estimated service and drive time, qualification/readiness results, status draft/confirmed/published, override reason; preserve original appointment window and separately revised agreed time.
- **Scheduling change/consent log**: requested alternate window, who contacted whom, acceptance/decline, timestamp, source, original window and updated confirmed window. Technician can propose; dispatch can see sync status.
- **Retailer authorization policy**: retailer/program ID, days or null for unverified, start-event definition, expiry treatment, warning thresholds, serviceability/pickup confirmation rule, authority/source of policy, effective date. **Retailer ticket**: external ticket ID, actual retailer-created timestamp (not internal SR-created time unless verified), deadline, state, parts ETA, visit count, disposal risk, data provenance, closure/claim verification.
- **Attention/work item**: deadline-risk/coverage-gap/callback follow-up, owner, due date, SR/assignment relation and resolution state. Reuse existing queue instead of a parallel disconnected alert table.

### Why not use ZIP-only polygons?

Postal ZIP boundaries may not match whole towns, and can change; town membership and geospatial polygon containment should agree only after verification. Use imported authoritative town geometry, let administrators adjust/explain exceptions, and run server-side point-in-polygon and intersection checks before assigning. Never claim zero gaps/overlaps merely because colored shapes look contiguous.

## Proposed dispatch decision order

1. Confirm the SR actually qualifies for scheduling (centralize existing readiness/triage/blocker rules, including parts and payment/customer blockers).
2. Determine location, warranty/payer/program and relevant geographic assignment rules.
3. Require qualified/available tech, check planned absence and practical remote coverage. No auto assignment to unqualified backup.
4. Honor committed customer window and any truly hard restriction; treat weaker time-of-day request as preference.
5. Calculate **time budget**: location-specific start, pickups, time between stops, visit duration, breaks/time constraints as configured and end-of-route travel visibility. Optimize *among feasible* schedules.
6. Show recommendation, warnings and reasons; dispatcher reviews/publishes. Midday additions and approved early arrivals communicate through shared state, preserving audit.

## Retailer deadline risk — proposed logic

- Policy with **verified** deadline: `deadline = retailer_created_at + policy_duration` in the relevant policy time zone/calendar definition; validate inclusive vs exclusive final day.
- Unknown policy: label **“deadline not verified”**, request policy check, and keep age visible. **Never silently default Home Depot/Best Buy to 21 days**.
- Draft warnings: 7 days remaining = watch; 3 days = escalate; past deadline = check authorization and appliance before dispatch. Thresholds configurable and **proposed**, not established company requirements.
- Before return trip, compare expected parts arrival, likely scheduling lead time, and deadline; ask office to verify appliance still exists if closure/disposal risk.
- Do **not** equate retailer closure with proven nonpayment; office must verify the claim rules.

## Screen blueprint

See [Canvas build starter](canvas-build-starter-2026-11-09.md) and illustrative SVG mockups:

- [Daily Dispatch Board](screens/dispatch-board-concept.svg)
- [Territory & Coverage editor](screens/territory-coverage-concept.svg)
- [Retailer Deadline Risk queue](screens/retailer-deadline-concept.svg)

SVGs are **design mockups with synthetic content**, not exported Power Apps screens.

## Build sequence for the next computer session

**P0: Preserve baseline** — Export the existing `RoutePlanningScreen` controls/complete solution from the tenant, collect current formula versions and inventory Dataverse schema. Avoid destructive paste/overwrite of working v4. Note that an earlier copy/paste created `PartsScreen_1`; import with care.

**P1: Complete existing session draft route** — On a known eligible test SR, verify Add to Draft, rendered stop, prevention of duplicates, date/tech locking, Clear unlock. Keep no BlueFolder writes. Then make a small dispatcher demo board on a new screen or non-destructive tab.

**P2: Retailer risk prototype** — Build a standalone **demo-only** Canvas collection and gallery using documented Power Fx in the starter; demonstrate Lowe's 21-day count and Home Depot “unverified”; then inspect source fields before connecting real data.

**P3: Territory test** — Validate geospatial prerequisites and map control preview permissions; display 1–2 **verified/sample** GeoJSON polygon overlays, not operational boundaries. Save/compare editor GeoJSON only after the provider/tenant's feature behavior is tested. Build coverage mapping as data-driven, not hardcoded.

**P4: Date/tech route planning** — Reuse Assignments, Visits, Service Requests, and existing parts readiness; add qualifications and coverage only after schema review. Draft and visualize; publish only after validation, idempotency and permissions tested.

## Unresolved questions

1. Exact PM window start (noon or 1 p.m.) and any contractual exceptions.
2. Where original retailer ticket-created timestamp lives (BlueFolder, retailer feed or separate system); actual Lowe's clock definition and payment/disposal policy; Home Depot, Best Buy policy values.
3. Exact SBB routing eligibility by program/warranty and how Samsung requests are distinguished in source records.
4. Whether formal technician acceptance vs acknowledgment is required for midday add-ons.
5. Existing territory source format and jurisdiction boundary source; who may publish geometry/coverage changes.
6. Technician starting point confirmation mechanism; actual availability/absence and pickup-data source.
7. Who approves overrides and planned out-of-territory/repeated-delay rescheduling.

## Verification / change log

- **Confirmed only by conversation:** operational rules above.
- **Confirmed in previous Studio checkpoint:** existing four-tab prototype, Dataverse backlog and selections, portions of readiness filtering, draft controls and known failed/blocked test paths.
- **Not verified:** actual territory or retailer tables, polygon containment, geospatial features enabled in tenant, live new screens, full workflow, routes, new YAML, auto-notifications, BlueFolder write-back.
- Reference docs: [Microsoft Canvas map](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/geospatial-component-map), [shape drawing **preview**](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/geospatial-map-draw-shapes), [geospatial prerequisites](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/geospatial-overview).
