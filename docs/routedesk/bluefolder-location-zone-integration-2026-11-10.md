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

## Leaving-for-work checkpoint — November 11, 2026
- User verified repeat discovery: Zone Match Count=1, CHECK Zone Is New=false, CREATE Service Zone skipped; Import Territory Count=1.
- Existing Zone Row output confirms cr746_servicezoneid and entity set cr746_servicezones, plus staging territory formatted value Imported — Territory Review. Exact source row GUID is known from user output but not needed in this checkpoint.
- Guided existing-zone count=1 guard, duplicate failure branch, and Existing Zone Row compose.
- varResolvedZoneId initialized as String at trigger level. Create branch sets from body('CREATE_Service_Zone')?['cr746_servicezoneid']; existing branch sets from outputs('Existing_Zone_Row')?['cr746_servicezoneid']. Resolved Zone ID compose after CHECK Zone Is New screenshot confirms correct existing GUID returned. Newly created zone branch variable output not separately retested.
- User added optional Service Location.BlueFolder Location ID and explicitly confirmed its alternate key Active. Column screenshot: schema cr746_BlueFolderLocationID; logical cr746_bluefolderlocationid. Other proposed BF metadata columns are not confirmed.
- FIND Service Location filters cr746_bluefolderlocationid against GET Customer Location.customerLocation.id, row count 2. Service Location Match Count screenshot confirms 0. No imported Service Location has yet been created in this flow.

### Next instructions supplied, NOT YET implemented
User explicitly deferred these until returning from work:
1. Add manual trigger Text input Country, because inspected BF response country is blank and Service Location Country was configured business-required. Enter confirmed country for test; do not claim automatic country derivation.
2. After Service Location Match Count, CHECK Location Is New: outputs('Service_Location_Match_Count') equals numeric 0.
3. Yes branch CREATE Service Location, mappings: Service Location Name <- formattedAddress; BF Location ID <- id; Street Address <- address; City <- city; State/Province <- state; Postal Code <- zip; Country <- trigger Country; Location Instructions <- notes. Address Line 2/Unit remain blank rather than inferred.
4. Service Zone lookup:
```text
concat('cr746_servicezones(', variables('varResolvedZoneId'), ')')
```
5. Save/run once and verify new location address/source ID/zone. Existing-location branch left empty pending guarded reuse/update handling.

### Remaining work
- Existing location count=1/>1 branches and zone preservation/conflict review; resolved location GUID for new/existing paths; link SR to Service Location via stable SR/location identity.
- Location uniqueness concurrent-create recovery and zone concurrent-create recovery; blank/oversized/invalid source checks; missing required address/country handling; existing-zone match-key backfill and inactive-record behavior.
- Current discovery requires valid staging territory even for existing zones; optimize dependency later if appropriate.
- Blank-zone currently stops whole discovery, so locations without zones are not imported by this flow yet; native OpsHub locations remain independent of BF references.
- No production batch/scheduled import or BF writeback enabled. No fresh flow export captured. Resume from deferred CREATE Service Location setup, not from zone discovery.

## Location resolution follow-up — November 11, 2026
- User supplied create-action output confirms Service Location creation and Country United States. It omitted both cr746_bluefolderlocationid and _cr746_servicezone_value; missing mappings were identified before further reruns.
- Supplied corrected CREATE Service Location mappings: BlueFolder Location ID = body('GET_Customer_Location')?['customerLocation']?['id']; Service Zone = concat('cr746_servicezones(', variables('varResolvedZoneId'), ')').
- User instructed to repair one intended existing row's source ID and zone rather than create another, and retain other candidate duplicates for review. Exact manual repair actions/zone value were not independently observed.
- Country input made optional. Country Input Compose initially self-referenced; corrected to trigger token. Then missing optional trigger field caused failure; confirmed trigger key text_1 and supplied safe expression coalesce(triggerBody()?['text_1'], ''). User confirmed blank-input test succeeded.
- CREATE Country expression: if(empty(trim(coalesce(outputs('Country_Input'), ''))), 'United States', trim(outputs('Country_Input'))). It is a saved-value fallback, not trigger-box prefill. No test of a fresh mapped create after all corrections was independently captured.
- Screenshot confirms FIND Service Location / Service Location Match Count now returns 1.
- Added instructions for top-level String varResolvedLocationId; new branch from body('CREATE_Service_Location')?['cr746_servicelocationid']; existing branch checks count=1 and uses first(body('FIND_Service_Location')?['value'])?['cr746_servicelocationid']; >1 fails. Resolved Location ID compose after branch.
- Latest screenshot verifies resolved location GUID 5d6cd672-0ede-f111-84e8-7ced8d717fa5. This differs from the earlier attached create-output row eb64d66b-11de-f111-84e8-7ced8d717fa5; possible earlier test rows remain to review. Do not silently merge/delete or assume the resolved row is that original create.
- Existing-location resolution reads ID only; does not overwrite native address/zone. Full actual flow definition remains unexported.

### Resume here
Link resolved location to SR using stable imported SR identity and verified source customerLocationId. Current manual flow starts from location ID only; do not arbitrarily attach a request without validating that request's source location. Inspect existing SR sync mapping to determine whether source customerLocationId is persisted or only present in connector response. Reuse existing request lookup and respect preexisting location overrides.
Still pending: independent zone/source-ID verification on intended mapped location; corrected fresh-create test; duplicate/orphan test-row review; blank-zone handling; concurrent unique-key conflict recovery; shared flow integration, export and scheduled operation.

## SR location linking checkpoint — November 12, 2026
- Inspected CREATE Service Request Peek code: entity arcom_servicerequests; source items('LOOP_-_Service_Requests') fields id, brand, applianceType, statusName, complaint, customerName, modelNumber, serialNumber, formattedAddress. Service Location initially unmapped; source customerLocationId exists in connector response but was not shown persisted by create mapping.
- Added per-iteration Source Customer Location ID Compose; run screenshots show nonzero IDs and "0". "0"/blank means unresolved, not a location to import. Loop ran batches of 43/44 requests; added lookups are read-only until explicit linking condition.
- DV - Find Service Location filters cr746_bluefolderlocationid against source ID, row count 2; SR Location Match Count counts value array.
- Initially all matches 0. Guided manual discovery of a nonzero location from current batch, then rerun same date range.
- Dataverse screenshot confirms imported source location 40612996 linked to zone P - ME CENTRAL EAST(2); prior source location 40506167 linked to R - ME SOUTH(N). Subsequent SR run confirms source 40612996 yields one location match.
- Existing SR Row output inspected: arcom_servicerequestid and relationship cr746_ServiceLocation; no populated location GUID value in supplied output. Read lookup property uses standard _cr746_servicelocation_value.
- In existing-request branch after original UPDATE Service Request, CHECK Can Link SR Location requires match count=1, existing location empty and source ID nonblank/nonzero. Dedicated LINK SR Service Location updates only Service Location using cr746_servicelocations(<matched cr746_servicelocationid>), row ID from Existing SR Row. Original general update's location mapping remains unchanged.
- RouteDesk screenshot confirms SR 104377 now displays linked Service Location matching its displayed service address. Repeat screenshot shows condition false and link action skipped; expected no-overwrite path under test instructions.
- New-request instructions: after CREATE Service Request, CHECK New SR Has One Location (count=1), yes -> LINK New SR Service Location. Row ID body('CREATE_-_Service_Request')?['arcom_servicerequestid']; only location populated from matched location row.
- First new-link placement was mistakenly inside existing-request branch, causing InvalidTemplate/runAfter validation failure. Zoomed designer screenshot identified it; user moved condition/link under CREATE in new-request branch. Next screenshot confirms correct structure.
- Latest run screenshot after move: Existing SR Row, original UPDATE, CHECK all succeed; false condition skips LINK. Confirms save/runtime validation of corrected flow for existing path. Exact SR/source count not displayed in latest crop.
- New-SR location link is configured but NOT execution-tested. Do not delete existing SRs to force branch tests. No discovery child-flow invocation/automatic missing-location creation is integrated into SR import yet.
- No fresh exported flow definition, concurrency/read-after-write override protection or production readiness certification. Current blank check reads Existing SR Row before general update; simultaneous human edits are not atomically protected.

### Next work
Make missing-location discovery reusable by SR import, preserving each iteration's identity and avoiding shared loop variables. First inspect solution child-flow readiness and actual discovery trigger/response/connection configuration. Handle missing/zero source IDs, blank zones, multiple-match errors, and country defaults explicitly; maintain existing OpsHub zone/location assignments. Keep new-SR branch test pending until an appropriate new source request exists.

## Child resolver parent test — November 12, 2026
- User copied working manual discovery into solution flow RouteDesk – Resolve Service Location; original manual flow retained.
- Run-only connection screenshot confirms both BlueFolder and Dataverse set to Use this connection, not caller-provided. Save instructed.
- Respond to a PowerApp or flow after Resolved Location ID returns Text serviceLocationId. Test parent RouteDesk – Test Location Resolver uses manual location/Country inputs -> Run a Child Flow -> Compose outputs.
- Action availability issue: Flows connector absent in initially opened test context but visible in resolver; corrected navigation to solution parent. Successful child-call screenshot confirms parent received location GUID.
- Blank-zone STOP No Zone in child replaced per instructions with Respond action: Text serviceLocationId = string(null), Text resultStatus = NoZone. Existing success response adds matching Text resultStatus = Resolved. Original empty literal expression rejected by designer; string(null) supplied instead.
- Latest parent-run screenshot verifies a returned GUID and resultStatus Resolved after response-contract changes. This verifies populated-zone success path; NoZone has NOT been tested with a genuinely blank zone.
- Other child failure paths (territory count, duplicates, API/Dataverse failure) remain failures; do not imply every path returns success. New-zone/location races and unique-key recovery remain pending.
- Child has NOT yet been integrated into the SR batch. Avoid shared loop variables; parent must requery location after discovery because pre-child query returns stale zero matches.
- Next guided integration: conditional child call for valid nonzero source location ID and zero initial matches, followed by refreshed location lookup/count and rewire existing/new SR linking to that refreshed result. Keep assigned SR locations unchanged; test a bounded SR sample before full date batch.
