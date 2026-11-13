# Coverage Explorer — planner Territories tab

Proposed screen derived from user-supplied current RoutePlanningScreen YAML. This is a reconstructed UI change, not a runtime-tested Studio export. The original is preserved in before-RoutePlanningScreen.pa.yaml.

## Apply
Add Service Territories, Service Zones and Service Locations as Canvas data sources. Replace the existing RoutePlanningScreen via View code with RoutePlanningScreen.pa.yaml; do not create duplicate controls/screens. Keep existing other data sources and varTheme palettes.

Select Territories. Initial load runs through btnCoverageRefresh; arrows expand/collapse territory and zone branches. Select labels for right-side detail. Locations offer navigation to existing LocationContactsScreen. Refresh tree clears expansion/selection and retrieves current data.

## Implementation
Flat local tree collection, node kind/ID/parent/depth/path, and expansion collection. Territory refresh loads roots; opening territory queries its zones; opening zone queries its locations. Child queries capture scalar GUID before filtering. Collapsing removes loaded descendants/expansion state. No Dataverse writes.

Known GUID columns:
- Service Territory: cr746_serviceterritoryid
- Service Zone: cr746_servicezoneid
- Service Location: cr746_servicelocationid

Each branch uses ForAll against a filtered source. Local collection loading is subject to Canvas data row limits (typically 500/2000); this is not a production-complete inventory browser. Includes all returned rows without active-status filtering. Unassigned zones/locations have no parent node in this first view; create an Unassigned branch later if required. Multi-day preferences remain soft guidance.

Existing route controls/data/actions are retained. Legacy placeholder/detail controls hidden only for Territories. btnPlannerTerritories additionally triggers first tree load; screen OnVisible appends coverage-loaded reset while retaining original route-loading formula. Original mixed-schema gallery Items remains unchanged but hidden on Territories. Zones/Capacity still demo tabs. Daily-route prototype limits are unchanged.

## Static checks
YAML reparses; all 41 original controls retained; 13 new controls; 20 original action/data/display-mode properties compared unchanged except Territories button action. Original OnVisible prefix preserved. No Power Apps import/compiler/browser test performed.

## Studio acceptance
1. Import succeeds with no missing-data-source/column errors.
2. Territories -> Imported — Territory Review -> zone -> actual linked location.
3. Expand multiple branches; collapse/reopen without duplicate nodes; Refresh resets tree.
4. Select each node kind; verify metadata, preferred days, and correct location-contacts navigation.
5. Daily Routes readiness/refresh/draft/visits and Dispatch Queue navigation still work.
6. Preview both themes and desktop widths. Save app after verification.

Pending runtime verification; no deployed/saved/published app claim.

## Studio observations — November 12, 2026
- User imported planner tree; screenshots verify expanding territory -> zone -> locations, selecting zone/location shows corresponding metadata, and Location Contacts action visible for location selection. Dark/light surfaces seen; complete responsive/accessibility verification not claimed.
- Original Daily Routes screenshot showed overlaps inherited from source layout. Supplied list Y below dropdown, draft empty label below heading/gallery, and visit/draft spacing fixes. A later circular-reference warning on galPlannerVisits.Y was addressed with one-way detail -> visits/draft -> empty-label formulas; actual final screen source not re-exported.
- Coverage tree panels were aligned below lblCoverageHint, with detail text offsets relative to details surface; final screenshot confirms separated panels and visible helper text.
- ZoneEditScreen complete YAML supplied; initial import failed PA1011 because form Layout was missing. Corrected Layout: Vertical in repository. Edit Zone action added separately to planner; user opened correct zone.
- Territory combo initially showed blank labels although direct diagnostic Concat proved data present. Working fix uses AddColumns Service Territories / TerritoryLabel, matching DefaultSelectedItems, and a typed LookUp in card Update. SelectionTagColor/Fill theme settings supplied and user set them. Latest repository screen incorporates those corrections.
- Screenshots verify Save Zone success banner, tree root refresh/collapse and selection reset, then selected zone shows Scheduling notes TEST – edit check and original Imported — Territory Review parent.
- Restoration/removal of test note, changed preferred days, changed parent territory, Cancel behavior and failure path are NOT verified yet. User must remove test note next.
- Supplied screen artifact is an updated reconstruction; current Studio remains authoritative until new export captured. Route/flow debugging was paused at user request for design work. Child integration end-to-end verification is still pending elsewhere.
