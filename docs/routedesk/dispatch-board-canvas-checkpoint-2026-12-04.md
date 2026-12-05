# RouteDesk Dispatch Board Canvas — Studio checkpoint (2026-12-04)

> **Evidence:** User-run Power Apps Studio changes, screenshots, and Power Fx/YAML shared in conversation through December 4, 2026. **Not a fresh solution export.** This file does not assert a tenant deployment, source/solution synchronization, or an end-to-end test of scheduling. Existing checked-in `docs/routedesk/ui/dispatch-board/DispatchBoardScreen.pa.yaml` predates this work and must not be overwritten from this narrative.

## Current screen and architecture

- Screen used for ongoing work: **`DispatchBoardScreen`** (temporary `V2` naming was dropped by the user after replacing the earlier screen; screen destinations should use the unsuffixed name).
- Existing board's proven read-only collection workflow was retained as the starting point: `Assignments` for selected date, `Technicians`, `Visits`; date navigation; load/refresh; per-technician horizontal lanes; nested appointment galleries; open-SR navigation to `DispatchQueueScreen`. No new flows or publish writes were introduced by this UI work.
- User built/rebuilt reusable `cmpRDTopBar`, lightweight sidebar navigation (imported as `cmpRDNavLite`; on-screen instance/component naming may have been normalized later), and new `cmpRDUserMenu`. **Verify actual current names via a new export** before changing repo component files. The old `cmpOpsNavigation` had caused Studio hangs; user removed it and recreated navigation. Do not blindly restore the old large component.
- Sidebar: icon-only collapsed vs expanded labels, controlled by screen-level `ctxRDBoardNavOpen`; dispatch board destination is `DispatchBoardScreen`.
- Top bar: avatar raises `OnUserMenuToggle` to screen; `Set(varRDUserMenuOpen, !varRDUserMenuOpen)`; separate `cmpRDUserMenu.Visible = varRDUserMenuOpen`; screen OnVisible initializes it to false. User reported success with open/close. Original in-component `conRDUserDropdown` removed; top bar instance reduced from 300px to **80px**, removing a click-blocking overlay above Refresh. The standalone menu contains Profile, Settings, Sign Out event hooks; **destinations/actions not verified**.
- Existing Refresh works after top bar/menu separation; user added `Reset(drpRDBoardTechnician)` to Refresh, which is also called by date controls. Changing the date resets technician selection to All Technicians.

## User-confirmed UI behavior and layout

1. Board title is date-aware: `Today's Dispatch` only for today; other dates display day-of-week Dispatch. The selected full date remains in subtitle.
2. KPI summary (Technicians, Appointments, In Progress, Attention); filter by appointment status, and additional `drpRDBoardTechnician` dropdown sourced from loaded `colRDBoardAppointments`. Selecting Dylan Leary showed only his lane, and All Technicians restored the board.
3. Technician lane header summarizes Total/AM/PM/Done/Attention using `ThisItem.LaneRecords`. Completion bar and percentage use `StateKey = "Finished"`, protect against zero denominators using `Max(1,total)`. Explicit empty gallery handling prevents blank phantom technician card for dates with zero loaded appointments.
4. Appointment cards were compacted to a fixed layout with appointment time, SR # and customer, address, `AM/PM | Past Due` or recorded status, color-coded left accent, and two buttons. Existing `StateKey`, `PastWindow`, `TechnicianMissing` fields drive attention/status; **do not exempt historical overdue appointments**, as unacknowledged/uncompleted historical visits remain actionable.
5. Address display cleans legacy `(Google Maps Verified)` wording with `Substitute` and `Trim`; one-off `Apartment Building` artifact intentionally deferred until normalized Service Locations address data is used. No Dataverse address writes.
6. `Open SR` continues existing dispatch-queue navigation. **Map** button launches Google Maps search via `Launch("https://www.google.com/maps/search/?api=1&query=" & EncodeUrl(address))` with an empty-address guard. User reported Google Maps button **success**.
7. November 25 screenshot showed 15 historical assignments, all flagged Attention: expected under current source where none were recorded complete/acknowledged. User confirmed historical BlueFolder import timezone issue was already corrected **for new imports**, but old assignments were **not refreshed**; do not treat these historical displayed times as current time-conversion defects and do not modify them during UI work.

## Known limitations / verification gaps

- No fresh `.pa.yaml` export of the actual current Studio screen or rebuilt component definitions has been committed. Checked-in older screen/component YAML may be stale. Export and diff before proposing a source-replacing change.
- Counts, lane aggregates, and technician list are derived from loaded records and can be limited by Canvas/Dataverse delegation and row limits. The board is a read-only status view, **not proof of safe appointment publish or authoritative readiness**.
- `StateKey` is derived from Visit/Assignment context; ensure lifecycle semantics (Completed versus Need Parts, missing visit, unassigned, overdue) are reconciled before production use. The status accent prioritizes missing-tech / Attention before overdue.
- `cmpRDUserMenu` event destinations (My Profile, Settings, Sign Out) remain unverified even though opening/closing was tested. Settings was removed from sidebar, not necessarily the profile dropdown.
- Historical BlueFolder timestamps need targeted resync as a **separate deferred migration task**; do not modify the display formula to mask old source data.
- Verify new header/sidebar behavior on Dashboard, Dispatch Queue, Route Planning and other screens; success confirmed on Dispatch Board only. Toolbar layout responsive behavior remains untested.

## Next Canvas work — Dispatch Queue (without new flows)

**First implementation slice:** inspect **live `DispatchQueueScreen` in Studio** side-by-side with its existing repository snapshot (`docs/routedesk/ui/navigation/DispatchQueueScreen.pa.yaml`), then apply **the same header/sidebar/menu shell** as the proven Dispatch Board, preserving the queue's established triage, blocker, role gates, record-open navigation and readiness/scheduling behavior. Do not recreate queue state management or share a per-row cloud readiness call. Begin with visual shell/navigation only and verify a dashboard/board → queue → request → back-navigation roundtrip.

**Acceptance tests:** (a) queue loads with Dispatcher/Admin permissions and existing filtering, (b) shared topbar does not block queue buttons, (c) profile dropdown opens and closes without intercepting underlying controls while closed, (d) collapsed sidebar icons remain clickable, (e) selecting Open SR from Dispatch Board takes the user to the same intended SR in Dispatch Queue, (f) no change to existing queue Dataverse writes or readiness checks.

**Source provenance:** User screenshots and hands-on confirmations in conversation; current repo artifacts were inspected for older `DispatchBoardScreen`, `DispatchQueueScreen`, and `cmpOpsNavigation` source. No service-record updates, solution exports, or tenant tests were performed by the assistant.
