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
