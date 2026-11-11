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
