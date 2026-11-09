# RouteDesk — Canvas-first screen concepts and build starter (2026-11-09)

> **Purpose:** An actionable evening build packet derived from the Nov 9 design discussion and actual [Nov 7 RoutePlanningScreen checkpoint](route-planner-checkpoint-2026-11-07.md). The SVG screens are **concepts**, not ready-to-import .msapp or Power Apps screen exports. Power Fx below is intended for an **isolated demo screen** (US-English comma argument separators) and has **not been tested in the user's tenant**.

## Screen direction and visual references

**Canvas-first, dark, roomy, task-oriented:** keep the existing `RoutePlanningScreen` four tabs and add task-specific pages rather than crowding one mega-screen. Suggested names below are **proposed** unless explicitly marked existing.

| Visual | Canvas use | Status |
|---|---|---|
| [Dispatch Board mockup](screens/dispatch-board-concept.svg) | `RoutePlanningScreen` Daily Routes + a future `scrDispatchDayBoard`; ready queue, route timeline, selected job and warnings. | Prototype tab exists; mockup not deployed. |
| [Territory & Coverage mockup](screens/territory-coverage-concept.svg) | Future `scrTerritoryCoverage`; read-only polygon map and coverage editor separate from live schedules. | Demo tab exists, no verified GIS or persistence. |
| [Retailer Deadline Risk mockup](screens/retailer-deadline-concept.svg) | Proposed `scrRetailerDeadlineDemo`; retailer policy, days remaining and parts/return-trip risks. | Not deployed. |

Respect existing controls: `RoutePlanningScreen`, `DispatchQueueScreen`, `drpPlannerReadiness`, `galPlannerMainList`, `galPlannerVisits`, `colPlannerRequests`, `colPlannerDraftStops`, `cmbPlannerTechnician`, `dpPlannerRouteDate`, `btnPlannerAddStop`, `galPlannerDraftStops`. Existing tests still need **successful eligible draft add + clear/unlock** and authoritative eligibility centralization.

## Tonight's low-risk implementation: retailer deadline demo (no new Dataverse tables)

1. In Power Apps Studio, save a copy/export of existing solution and **do not replace** the live RoutePlanningScreen.
2. Create a new **blank** screen named `scrRetailerDeadlineDemo` in the *same* Canvas app.
3. Select the new screen's **OnVisible** property and paste the demo collection formula below.
4. Insert a vertical gallery `galRetailerRiskDemo`; set its **Items** property to the sorted formula below.
5. In the gallery, add title labels and use the **Text** formulas below. Use selected row detail to see deadline, retailer policy and reason.
6. Check Lowe's sample shows **4 days left**, Home Depot reports **Policy not verified**, and expired sample shows **Past deadline**. Do not connect to real customer data until dates and retailer terms are verified.

### `scrRetailerDeadlineDemo.OnVisible` — synthetic fixtures

```powerfx
ClearCollect(
    colDemoRetailerTickets,
    {
        TicketId: "DEMO-LOWES-01",
        Retailer: "Lowe's",
        RetailerCreatedOn: DateAdd(Today(), -17, TimeUnit.Days),
        DeadlineDays: 21,
        PartState: "Waiting Parts",
        Status: "Return needed"
    },
    {
        TicketId: "DEMO-LOWES-EXPIRED",
        Retailer: "Lowe's",
        RetailerCreatedOn: DateAdd(Today(), -23, TimeUnit.Days),
        DeadlineDays: 21,
        PartState: "Needs verification",
        Status: "Check authorization / appliance"
    },
    {
        TicketId: "DEMO-HOMEDEPOT-01",
        Retailer: "Home Depot",
        RetailerCreatedOn: DateAdd(Today(), -12, TimeUnit.Days),
        DeadlineDays: Blank(),
        PartState: "Diagnosed",
        Status: "Retailer policy not verified"
    },
    {
        TicketId: "DEMO-BESTBUY-01",
        Retailer: "Best Buy",
        RetailerCreatedOn: DateAdd(Today(), -3, TimeUnit.Days),
        DeadlineDays: Blank(),
        PartState: "Diagnostic pending",
        Status: "Retailer policy not verified"
    }
)
```

### `galRetailerRiskDemo.Items`

```powerfx
SortByColumns(
    AddColumns(
        colDemoRetailerTickets,
        DaysLeft,
        If(
            IsBlank(DeadlineDays),
            Blank(),
            DateDiff(
                Today(),
                DateAdd(RetailerCreatedOn, DeadlineDays, TimeUnit.Days),
                TimeUnit.Days
            )
        )
    ),
    "RetailerCreatedOn",
    SortOrder.Ascending
)
```

**Row title label `Text`**:

```powerfx
ThisItem.Retailer & "  |  " & ThisItem.TicketId
```

**Row risk label `Text`**:

```powerfx
If(
    IsBlank(ThisItem.DaysLeft),
    "Deadline policy not verified",
    ThisItem.DaysLeft < 0,
    "Past deadline by " & Text(-ThisItem.DaysLeft) & " day(s)",
    ThisItem.DaysLeft <= 3,
    "Escalate: " & Text(ThisItem.DaysLeft) & " day(s) left",
    ThisItem.DaysLeft <= 7,
    "Watch: " & Text(ThisItem.DaysLeft) & " day(s) left",
    Text(ThisItem.DaysLeft) & " day(s) left"
)
```

**Row detail label `Text`**:

```powerfx
ThisItem.PartState & "  •  " & ThisItem.Status
```

**Optional row risk label `Color`**:

```powerfx
If(
    IsBlank(ThisItem.DaysLeft), RGBA(180, 188, 202, 1),
    ThisItem.DaysLeft <= 3, RGBA(255, 128, 109, 1),
    ThisItem.DaysLeft <= 7, RGBA(255, 196, 93, 1),
    RGBA(107, 222, 184, 1)
)
```

*Notes:* These are illustrative day-based calculations, **not** definitive contractual cutoff logic. Real dates may be time-zone sensitive, based on calendar vs business days or inclusive/exclusive dates. Retrieve exact original retailer ticket creation date; do not use Dataverse record creation as a substitute without verifying source semantics. Unknown policy stays unknown.

## Territory map proof of concept — do not confuse shapes with assignment engine

Microsoft currently documents a Canvas **Map** control with polygon/GeoJSON shapes and a **preview** freehand shape drawing/editor feature. Enabling geospatial full support requires environment admin approval and DLP review, and the map requires an internet connection. Do not design core operations that depend on an unverified preview feature.

**Safe first pass:** use one sample GeoJSON shape and a gallery showing territory name, selected tech, effective date and exception; do **not** publish assignments. In Studio:
1. Insert > Media > **Map** on a new `scrTerritoryCoverageDemo` screen.
2. Confirm map availability and prerequisites in the tenant.
3. Configure `Shapes_Items` to a collection/table containing GeoJSON string + label; map `ShapeGeoJSONObjects` and `ShapeLabels` to its column names following the [control documentation](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/geospatial-component-map).
4. Only in development, enable **ShapeDrawing** / **ShapeEditingDeleting** if the preview switches are available. Observe `GeoJSON` output and `OnShapeCreated` before attempting persistence.
5. Compare town polygons to ZIP coverage; design overlap/gap tests **outside** the drawn map UI. Actual point-in-polygon and polygon validation should be in a trusted data/service layer, not approximated with a Canvas gallery filter.

No actual geographic boundaries or demo coordinate fixtures are supplied here; don't accidentally make a fake territory operational.

## Suggested control layout (manual creation, no guessed whole-screen YAML)

- `scrRetailerDeadlineDemo`: heading (top); compact filter row (retailer, urgency, appointment status); wide `galRetailerRiskDemo` left (~65%); selected ticket detail right (~35%); footer for source policy and warning.
- `scrTerritoryCoverageDemo`: left territory list with code/coverage/assigned tech; map in center; inspector right with manufacturer-program exceptions, effective dates and validation warnings.
- Existing Daily Routes tab: maintain readiness dropdown and draft area; add a **clear visual distinction** among backlog, eligible-to-schedule, draft, and published route stops. No stop is customer-confirmed merely because it appears in a draft.

### Minimal *unverified* Power Apps Studio clipboard YAML sample

Power Apps Studio **Code view** accepts YAML copied in the editor's particular format. The version/control schema can change. The example below follows the same control-family/version style observed in the November 7 checkpoint but has **not** been pasted and verified; prefer copying an existing working Label from Studio via **View code** and editing its properties to match. **Do not paste this over an existing screen.**

```yaml
- lblRetailerRiskHeader:
    Control: Label@2.5.1
    Properties:
      Text: ="Retailer Deadline Risk"
      X: =24
      Y: =24
      Width: =520
      Height: =48
      Size: =22
      Color: =RGBA(237, 243, 251, 1)
```

We intentionally do **not** supply a reconstructed whole-screen paYAML because the Nov 7 prototype is only documented by chat/screenshots, not an exact export. Modern `*.pa.yaml` source files are produced by Power Platform source control and may be **read-only/non-importable** as a pasted artifact. For a reliable copyable screen: right-click an actual Studio control > **View code** > **Copy**, paste into the same tenant, verify control creation and formulas, then export the solution.

## Definition of done for the next session

- Existing v4 untouched and new demo page added in Studio.
- Gallery loads four synthetic retailer rows; risk values and unknown-policy behavior correct.
- No fake Lowe's/Best Buy/Home Depot deadline assumptions written into production.
- Studio-export path and Dataverse schema captured for repository synchronization.
- Map enabled/disabled status and actual available shapes/drawing properties noted, with decision whether preview acceptable for experiments.
- Only then plan live deadline records, territory/coverage persistence, and route publication.

## Technical sources

- [Microsoft: Canvas control Code view](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/code-view)
- [Microsoft: .pa.yaml source files and limits](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/power-apps-yaml)
- [Microsoft: Canvas map control](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/geospatial-component-map)
- [Microsoft: Shape drawing preview](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/geospatial-map-draw-shapes)
- [Microsoft: Map prerequisites/admin policies](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/geospatial-overview)
