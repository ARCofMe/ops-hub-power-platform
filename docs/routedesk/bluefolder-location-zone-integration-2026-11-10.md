# BlueFolder location-zone integration checkpoint

## User-reported setup
- Four contact screen refresh YAML files imported; user reported done x4. Detailed post-refresh regression not independently observed.
- Environment table searches returned no Territory/Zone/Coverage matches.
- Service Territory created: primary Service Territory Name; Description multiline; Territory Code text.
- Service Zone created: primary Service Zone Name; required Service Territory lookup; Zone Code; Description; Preferred Service Days multi-choice; Scheduling Notes. Weekday screenshot values Monday 151650000 through Sunday 151650006.
- Optional Service Location.Service Zone lookup reported added. Actual metadata/export not independently inspected.
- User confirms current BlueFolder assigned zones are text on customer location records. Do not invent Maine groupings as authoritative zones.

## Source endpoint supplied by user
POST /api/2.0/customers/getLocation.aspx:
request/customerLocationGet/customerLocationId (numeric required).
Response customerLocation fields include customerLocationId, customerId, addressCity/Country/PostalCode/State/Street, isPrimary, locationName, locationNotes, phone, primaryContactId, serviceManagerId, technicianId, zone.

## Inspection of ARCofMe/bluefolder-api main
- bluefolder_api/customer_locations.py has get_location and a parser already preserving zone.
- But its domain is singular customer, get_location sends id instead of documented customerLocationId, and no plural-customers override is supplied on that call. This differs from user-supplied API contract. get_by_customer_id also uses singular-domain list; enumeration contract requires separate validation.
- bluefolder_api/customers.py:get_location_by_id uses plural customers and customerLocationId, but requires customerId unnecessarily relative to supplied contract, includes it in request, returns raw XML and catches all exceptions as empty response.
- bluefolder_api/web_api.py has no customer-location JSON route in inspected main source. Existing facade covers health, users, service requests/materials, items and assignments.
- Location parser omits addressCountry, phone and primaryContactId from its normalized output despite supplied response contract.
- Source inspection only: deployed wrapper version, live endpoint response and credentials not verified. No wrapper edits/deployments or BlueFolder/Dataverse writes performed.

## Next implementation slice
Correct SDK documented location-get route/payload, preserve zone and identity fields, add read-only JSON facade route using existing authentication/error conventions, and test with mocked official XML contract. Then verify one known location through deployed connector before any batch import.
Inventory distinct source zones with counts, preserve exact raw string and source location ID, review normalization/duplicates and map to Service Zone. Territory parent assignment needs explicit user confirmation because BF zone text does not establish territory. Current required territory lookup means staging/review must precede zone creation; do not invent parents.
Inspect/add source-ID fields and uniqueness intentionally before upserts; do not match locations by address text alone. Blank/unmapped zones remain for review. Existing migration owner/override rules remain undecided.

## Wrapper implementation PR
- User authorized wrapper update and PR; branch fix/customer-location-json-endpoint pushed and [PR #18](https://github.com/ARCofMe/bluefolder-api/pull/18) opened, unmerged. GitHub subsequently reports mergeable.
- Corrected customer_locations.get_location to documented plural customers path and customerLocationId payload; added XML status and returned-ID checks.
- Added read-only GET /customer-locations/{locationId}, normalized customerLocation envelope, raw zone preservation and additive country/phone/primaryContactId fields, existing wrapper authentication, invalid-ID/error handling.
- [Connector contract/sample](https://github.com/ARCofMe/bluefolder-api/blob/fix/customer-location-json-endpoint/docs/customer-location-connector.md) prepared for next action setup.
- Focused tests: 27 passed. Full suite: 137 passed, six failures reproduced against unchanged API source (123 passed, same six failures) after same existing fixture repairs. PR details baseline issues; no claim all tests green.
- Existing malformed web-test newline and stale FakeUsers signature repaired to enable regression checks. No production BlueFolder calls, mutations, connector setup, deployment or merge performed.
- Next: review/merge/deploy PR, verify a known location, then define GetCustomerLocation connector action using the documented response. Batch zone import remains separate.

## Bedtime checkpoint — November 10, 2026 (client local date)
- User reported PR #18 merged and wrapper deployment/connector request setup completed. GetCustomerLocation live response confirmed normalized customerLocation object and zone R - ME SOUTH(N). Source fields primaryContactId/serviceManagerId/technicianId were "0"; treat as unassigned when later mapping lookup IDs. No customer address/phone payload stored in this checkpoint.
- User clarified BlueFolder is being replaced. Agreed migration design: discover zones into OpsHub, preserve source where needed, do not make BF IDs mandatory for native records or overwrite dispatcher-owned zone settings.
- No Service Location BF migration columns/key have been confirmed. Prior screenshot showed only native address/location fields; do not assume source location-ID mapping exists.
- Created staging Service Territory Imported — Territory Review with Territory Code IMPORT-REVIEW, user reported setup. Pasted flow territory output independently confirms name/code and metadata: entity set cr746_serviceterritories; primary GUID cr746_serviceterritoryid.
- Service Zone key Zone Match Key Unique screenshot confirms Active, single column Zone Match Key. Metadata: cr746_zonematchkey; zone primary name cr746_servicezonename; territory lookup schema cr746_ServiceTerritory.
- Guided manual flow RouteDesk – Discover Service Zone: text Customer Location ID -> GET Customer Location -> Compose Zone Name from zone output -> Zone Match Key = toLower(trim(coalesce(outputs('Zone_Name'), ''))).
- Empty match key condition: true terminates succeeded STOP No Zone; nonempty proceeds. FIND Existing Zone lists Service Zones with escaped OData zone-match-key filter, row count 2. Zone Match Count = length(body('FIND_Existing_Zone')?['value']). Screenshot confirms initial 0.
- FIND Import Territory filters cr746_territorycode eq 'IMPORT-REVIEW', row count 2. Import Territory Count screenshot confirms 1. Added Import Territory Row diagnostic via first(value) to inspect actual metadata.
- Guided guard count=1 (otherwise Failed), then CHECK Zone Is New count=0. CREATE Service Zone in yes branch uses trimmed Zone Name, normalized Zone Match Key, staging description and territory binding:
```text
concat(
    'cr746_serviceterritories(',
    first(body('FIND_Import_Territory')?['value'])?['cr746_serviceterritoryid'],
    ')'
)
```
- Latest Dataverse screenshot verifies new Service Zone Name R - ME SOUTH(N) and Zone Match Key r - me south(n), Created On November 10, 2026 8:39 PM. Territory field not visible in screenshot; verify binding independently next.
- User stopped for bed immediately after first successful create. Second-run count=1 / create-skipped test NOT yet confirmed. Flow save state implied by test, export/source not captured.

### Resume next session
1. Run same location again: expect Zone Match Count 1 and CREATE Service Zone skipped; exactly one zone remains.
2. Verify created zone Service Territory = Imported — Territory Review.
3. Complete explicit existing-zone result/reuse and duplicate (>1) failure paths. Current skip behavior alone does not return resolved zone ID. Unique key prevents duplicate writes but concurrent conflict recovery is not implemented.
4. Blank-zone test; do not create empty zones. Existing non-imported zones need match-key backfill before discovery.
5. Resolve zone GUID for both new and existing paths, then design Service Location/SR identity linkage using existing customerLocationId. No address-text matching, blind source overwrite or automatic location-zone assignment is claimed.
6. Capture actual flow definition and update checkpoint. Batch discovery, import scheduling, error/retry handling and permissions remain pending; no scheduled production sync enabled.
