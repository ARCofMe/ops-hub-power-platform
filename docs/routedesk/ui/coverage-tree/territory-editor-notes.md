# Territory editor

Reconstructed TerritoryEditScreen plus planner navigation buttons. Static YAML parsing passed; not Studio import/runtime tested.

Create blank TerritoryEditScreen and replace its code with TerritoryEditScreen.pa.yaml. Add the two top-level controls from territory-buttons.pa.yaml to RoutePlanningScreen, outside galleries/forms. Existing ZoneEditScreen and Location Contacts actions share the selected-detail action position with mutually exclusive NodeKind visibility.

Fields: Service Territory Name (required), Territory Code (optional, 30 chars), Description. New Territory sets blank variable and NewForm; Edit Territory retrieves original record by cr746_serviceterritoryid and EditForm. Do not add EditForm to screen OnVisible: it would override NewForm.

Save submits; OnSuccess refreshes Service Territories and rebuilds collapsed tree roots. Cancel resets form and Back. Existing zones/locations are not moved; use Edit Zone to reassign territory. Existing IMPORT-REVIEW code is used by migration flow: do not change that code during a visual test.

Test on synthetic TEST territory: create with code TEST-UI; confirm root appears, reopen edit and change description, save and confirm persistence; Cancel discards; empty name blocked. No database uniqueness rule introduced. Preferred-day zone save was reported working before this proposal; generated form behavior and territory reassignment still need explicit tests.

No production publication, source export or deployment claimed.

## User verification
- Screenshot confirms New Territory save succeeded and TEST – Territory Editor appears as a root beside Imported — Territory Review.
- User confirmed subsequent test instructions: edit description and save, view persisted description, reopen/change/Cancel, and confirm last saved description retained.
- Territory create/edit/Cancel and tree refresh are now user-confirmed on synthetic data. Actual coverage names/boundaries and zone reassignment have not yet been tested or finalized.
- Real staging territory was instructed left unchanged. Test territory remains; do not automatically delete without checking linked zones.
- Next: agree real territory groupings, create one confirmed territory, move one approved zone using Edit Zone, verify existing locations remain under that zone.
