# RouteDesk canvas dashboard — visual implementation checkpoint (2026-11-30)

**Scope:** RouteDesk Power Apps canvas app, based on user-provided Power Apps Studio YAML and screenshots reviewed in the project conversation. Studio is authoritative for runtime state. This note documents progress and does **not** imply that a current tenant solution export or all component source is checked into Git.

## Dashboard layout (visually verified)

- Top navigation: reusable `cmpRDTopBar` with page title/subtitle, theme color inputs, search placeholder/control, notification icon, initial-based avatar, signed-in user dropdown. Avatar open/close was tested. Profile/Settings/Sign Out events exist; actual destinations deferred.
- Top KPI row: five instances of `cmpRDStatCard` — Open, In Progress, Completed, Waiting on Parts, Ready to Route. Reusable inputs: `CardTitle`, `CardValue`, `Subtitle`, `AccentColor`, `CardIcon`, `TrendText`, `ShowTrend`; `OnCardSelect` exists but clicking is **not functional reliably** (see defect below).
- Middle dashboard row: `cmpRDDispatchPanel` (technician list, stops, AM/PM window and colored dispatch status with `TechnicianData` table input); `cmpRDRoutesPanel` (theme-aware map placeholder, title/count inputs); `cmpRDQuickActions` (New Service Request, Schedule/Route, Parts Orders, Technicians, Territories; customizable theme and event hooks). Intended desktop proportions about 40% / 35% / 25%; latest screenshots show all three panels side by side.
- Bottom dashboard row: `cmpRDServiceStatusPanel` (native pie chart and custom legend sharing `StatusData` table input; computed total), `cmpRDPartsPanel` (Pending, Arrived/Ready, Returns/DOA counts and theme inputs), `cmpRDAlertsPanel` (Route exceptions, appointments to confirm, warranty blockers and theme/count inputs). Latest screenshot shows the three panels aligned and fully visible.
- Scroll/height fix: `conRDHomeScroll` uses vertical scrolling; `conRDHomeContent.Height` was revised to include the new dashboard bottom row rather than only the legacy home cards. Dashboard row component heights account for parent padding. User screenshots after changes show panel bottom edges and scroll access.

### Illustrative data — NOT live metrics

The sample KPI values are Open **24**, In Progress **8**, Completed **16**, Waiting on Parts **12**, Ready to Route **7** (displayed pie total **67**). Sample dispatch rows list four technicians, their stops/windows and visual statuses. Parts counts **3 / 5 / 1** and alert counts **4 / 8 / 2** are placeholders. Routes shows **0** with a globe placeholder, not a functioning map.

**Critical semantic dependency:** status categories may overlap (e.g. Open and Waiting on Parts). Before presenting a pie “Total SRs” as an actual distinct-SR count, define and test mutually exclusive status classification or a precedence rule; do not simply sum independently filtered counts.

## Known issues and limitations

1. **KPI card click overlay:** `cmpRDStatCard` contains transparent `btnRDStatClickOverlay`, a direct sibling of the background container. In testing it visually covered the card when tinted red but only a thin strip near the bottom showed reliable hover/click behavior. Explicit dimensions/position and Bring to front did not resolve this; deliberately deferred. Do not mark `OnCardSelect` functioning.
2. **No live data bindings yet** for dashboard KPI/counts, dispatch panel, Parts & Inventory, or Alerts. Avoid treating synthetic records as operational facts.
3. **Map placeholder only** — no geocoding, pins, territory polygons or real route rendering integrated.
4. Search, notification bell, Quick Actions and navigation event destinations remain unconnected or unverified.
5. Responsive/tablet widths, dark/light theme integration, loading/empty/error states, and accessibility need follow-up testing.
6. The legacy dashboard Dataverse controls remain in the screen. Preserve them until a deliberate migration/replacement decision.
7. A complete, fresh Power Apps Studio export of the new components is not yet present in this checkpoint. Capture paYAML or solution export for source parity.

## Verified code context captured from Studio

In a provided `conRDHomeScroll` YAML excerpt:
- `conRDHomeScroll.LayoutOverflowY = LayoutOverflow.Scroll`
- `conRDHomeContent` is a manual-layout child with content height originally tied to `conRDHomeCards`
- `conRDDashboardStats` contains five `cmpRDStatCard` component instances
- `conRDDashboardMainRow` holds `cmpRDDispatchPanel_Dashboard` and `cmpRDRoutesPanel_Dashboard` in the earlier excerpt; the subsequent screenshots show Quick Actions and the completed bottom row too.

The excerpt is partial relative to the final screenshot; don't copy it as a current full screen export.

## Next development work (priority order)

1. **Save/export and compare** a current Studio solution or paYAML of dashboard/components; reconcile with existing repository artifacts and record date/environment without secrets.
2. **Define data semantics**: selected date scope; Open/In Progress/Completed vs parts/readiness; technician/assignment relationship; ownership and status source of truth. Validate with actual Dataverse schema and migration freshness before formula implementation.
3. **Prove one live end-to-end KPI** with correct, delegated Dataverse filters and appropriate loading/error/empty behavior; then feed the *same validated aggregation* to KPI cards and chart/legend.
4. Bind today's technician gallery to real assignments and correct stop count/windows, with date and technician filtering.
5. Bind PartsDesk counts and readiness/route/appointment/warranty alerts to verified records.
6. Wire component event hooks and fix the deferred KPI overlay hit area with reproducible input tests.
7. Add actual map only when geocoded service locations and permission/territory rules are ready.
8. Review responsive sizing, contrast, clipped controls, accessibility and layout at tablet/desktop widths.

## Acceptance checks for next session

- Exported source matches the current Studio layout; no previously working screens or legacy data controls overwritten.
- Changing one test status count updates both the corresponding KPI and legend/chart consistently.
- Distinct service request total matches a separately verified Dataverse query under the selected date and status classification.
- Switching selected date updates relevant cards, technician rows and alert counts consistently.
- No cards or bottom panels clipped at supported screen widths; avatar dropdown remains usable.
- All interactive controls either work or are visibly marked as not wired; no false success state.

**Source provenance:** Power Apps Studio screenshots and user-pasted component/screen YAML in the project conversation, reviewed November 29–30, 2026. No tenant runtime or Dataverse queries were executed from this GitHub documentation update.
