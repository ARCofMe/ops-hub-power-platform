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
