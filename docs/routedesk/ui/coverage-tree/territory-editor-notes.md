# Territory editor

Reconstructed TerritoryEditScreen plus planner navigation buttons. Static YAML parsing passed; not Studio import/runtime tested.

Create blank TerritoryEditScreen and replace its code with TerritoryEditScreen.pa.yaml. Add the two top-level controls from territory-buttons.pa.yaml to RoutePlanningScreen, outside galleries/forms. Existing ZoneEditScreen and Location Contacts actions share the selected-detail action position with mutually exclusive NodeKind visibility.

Fields: Service Territory Name (required), Territory Code (optional, 30 chars), Description. New Territory sets blank variable and NewForm; Edit Territory retrieves original record by cr746_serviceterritoryid and EditForm. Do not add EditForm to screen OnVisible: it would override NewForm.

Save submits; OnSuccess refreshes Service Territories and rebuilds collapsed tree roots. Cancel resets form and Back. Existing zones/locations are not moved; use Edit Zone to reassign territory. Existing IMPORT-REVIEW code is used by migration flow: do not change that code during a visual test.

Test on synthetic TEST territory: create with code TEST-UI; confirm root appears, reopen edit and change description, save and confirm persistence; Cancel discards; empty name blocked. No database uniqueness rule introduced. Preferred-day zone save was reported working before this proposal; generated form behavior and territory reassignment still need explicit tests.

No production publication, source export or deployment claimed.
