# RouteDesk customer and contact requirements (2026-11-07)

## Status and evidence
User explicitly requires landlord/tenant situations and additional contact names/numbers beyond the service request point of contact. Repository search found general customer/location/contact direction in foundation-architecture-2026-11-04.md, but no detailed landlord/tenant implementation contract. The following design is proposed, not implemented or a verified tenant schema.

## Confirmed requirements
- Support landlord and tenant situations.
- Support multiple named contacts and phone numbers beyond the primary POC on a service request.
- Carry this into the shared customer/contact system rather than only planner text fields.

## Proposed model for review
- Reuse existing Dataverse customer/account, contact, service-location and equipment entities where appropriate; inspect live schema first. Do not create duplicates based on historical solution snapshots.
- Customer/account represents the individual or organization relationship; person contacts are reusable across properties and requests.
- Service location includes unit/apartment identity. Landlord/property-manager relationships and tenant occupancy have effective dates, so moving out does not rewrite past request history.
- Use relationship records to associate contacts with customers, locations and specific requests. Roles are contextual and may be multiple: requester, owner/landlord, tenant/occupant, property manager, access contact, repair approver, billing contact, alternate contact.
- Separate role from authority: being reachable or providing access does not establish permission to approve repair costs or responsibility for payment.
- Each contact can have multiple labeled phone/email channels, preference, communication permission and verification details. Do not infer SMS permission from presence of a phone number.
- Request-level contact choices can override location defaults without overwriting another person's primary contact or changing unrelated requests.
- Make scheduling contact, day-of-service/access contact, repair approver and billing contact explicit. Record preferred/fallback order and relevant access instructions.
- Preserve request/appointment communication and authorization history when contact details or occupancy change; distinguish the historical recipient from current contact information.
- External portal visibility must follow authorized customer/property/request relationships, not a matching phone number or a role label alone.

## Expected UI
- RouteDesk request Contacts panel: name, contextual roles, labeled phone/email, preferred use, primary/alternate order and explicit approval/billing authority.
- FieldDesk: day-of-service and access contacts with call actions and relevant instructions; approval contact visible when required.
- Keep existing imported SR POC as source data until explicit reconciliation. Never assume it represents landlord, occupant, payer or approver.
- Example: landlord owns appliance and approves charges, tenant schedules and grants access, property manager is fallback; billing recipient is selected explicitly.

## Next implementation step
Inventory live Accounts/Contacts/customer/location tables, existing SR lookups and BlueFolder contact mappings. Then agree minimum relationships and role/authority fields before adding schema or UI. No tenant changes, contact imports or production communications were performed by this documentation update.

## Live schema inspection — user screenshots (2026-11-07)
- Standard Account and Contact appear in environment table list outside the custom solution table listing. Contact Properties confirms schema Contact, logical name contact, standard table with user/team ownership.
- Contact All columns screenshots confirm Full Name (primary name), Email and additional email fields, Mobile Phone, Home Phone, Business Phone, Business Phone 2 and communication preference fields. Logical names for individual channel columns were not independently opened.
- Company Name is schema ParentCustomerId, data type Customer, optional. Standard Customer lookups can target Account or Contact; this single parent relationship cannot represent all contextual property/request roles.
- Service Request Custom columns screenshot shows Customer Name (arcom_CustomerName, text), Customer Phone (arcom_CustomerPhone, phone), Service Address (arcom_ServiceAddress, text) and Linked To Service Request lookup; no customer/contact lookup is visible in that custom-column listing. This is not proof of absence from All columns/relationships.
- Preserve imported customer name/phone/address. Contact import, matching/deduplication, relationship creation and source reconciliation have not been implemented.
- Next guided setup: add existing Contact and Account tables to ARCOM OPS HUB solution, selecting only required objects rather than all objects. Then inspect/define request-contact relationship table to support multiple people and contextual roles; location/occupancy modeling remains proposed.

## Studio setup follow-up — Service Request Contacts (2026-11-07)
- User confirmed adding existing Account and Contact to ARCOM OPS HUB.
- Guided creation of Service Request Contact / Service Request Contacts, primary name Service Request Contact Name, user/team ownership, attachments off. User reported adding all columns; exact table/column schema names and metadata have not been exported or independently confirmed.
- Supplied column contract: Service Request (business-required lookup to Service Request), Contact (business-required lookup to Contact), Roles (multi-select Choice), Contact Priority (optional whole number, minimum 1, lower first), Contact Instructions (optional plain multiline text).
- Screenshot verifies choice labels/values: Requester 886400000; Landlord / Owner 886400001; Tenant / Occupant 886400002; Property Manager 886400003; Scheduling Contact 886400004; Access Contact 886400005; Repair Approval Contact 886400006; Billing Contact 886400007; Alternate Contact 886400008.
- User replied done after instruction to confirm multi-select, save, and Publish all customizations. Treat as user-reported completion, not an independently inspected publish or export.
- Roles identify contact purposes; Repair Approval Contact does not record actual repair authorization, and Billing Contact does not establish liability. Separate authority/payment fields remain undesigned/unimplemented.
- No contact or relationship test rows, request UI, phone actions, deduplication, data migration or portal access have been verified. Next test: two clearly synthetic Contacts linked to the same dedicated test SR with multiple contextual roles. Never infer landlord/tenant roles for an existing customer.

## Studio test — request contact gallery (2026-11-07)
- User screenshot confirms synthetic SR TEST-CONTACT-001, labeled TEST ONLY with no service location, appears in DispatchQueueScreen. Screenshot shows Needs Action selection, blank customer phone, complaint warning not to dispatch.
- Service Request Contacts source and galRequestContacts gallery were supplied. Items filters by scalar galServiceRequests.Selected.Service Request Number and sorts Contact Priority ascending. Row label uses Contact.Full Name, Concat(Roles, Text(Value), ", "), and Contact Instructions.
- Screenshot verifies TEST Tenant before TEST Landlord. Tenant roles display Tenant / Occupant, Scheduling Contact, Access Contact. Landlord roles display Landlord / Owner, Repair Approval Contact, Billing Contact (the latter is an additional test role visible in screenshot).
- Multiple contacts per request and multi-select role rendering are observed. Priority order is consistent with intended 1/2 setup; exact stored numeric values were not separately inspected.
- Gallery overlaps existing request-detail fields and clips landlord instructions. Next supplied layout fix places gallery in a right-side column with larger row height; not yet verified.
- Actual authorization, billing liability, phone actions, role-specific communication routing, property/occupancy relationships, and tenant export remain pending.

## Studio follow-up — contact layout and phone display (2026-11-07)
- Screenshots confirm galRequestContacts moved to a separate right column, with readable roles and full test instructions, resolving prior overlap/clipping for these rows.
- Updated row Text reads Contact.Full Name, multi-select Roles, Contact.Mobile Phone, Contact.Business Phone and Contact Instructions. Latest screenshot confirms both test contacts show Mobile: Not provided and Business: Not provided, independently of the SR Customer Phone field.
- This verifies blank-phone rendering; populated numbers, updates, and call actions have not been tested.
- Next verification: switch to an unrelated SR and confirm test contacts disappear, then return to TEST-CONTACT-001 and confirm tenant/landlord reappear. No result for that isolation test yet.

## Studio follow-up — contact isolation and editing (2026-11-07)
- User confirmed request-switch isolation test: unrelated SR hides test contacts; returning to TEST-CONTACT-001 restores them.
- Contacts source and ContactEditScreen/frmContactEdit added. Form fields supplied: First Name, Last Name, Mobile Phone, Business Phone, Home Phone, Email. Item is varContactToEdit.
- Corrected initial Edit Person placement/scope confusion: original request gallery galRequestContacts on DispatchQueueScreen owns row button btnEditRequestPerson; button sets varContactToEdit = ThisItem.Contact, calls EditForm, then navigates. Extra control named galCERequestContacts on edit screen was instructed to clear OnSelect/remove; final removal not independently verified.
- Screenshot confirms form opens TEST Tenant. Supplied Save uses SubmitForm; form OnSuccess sets variable from LastSubmit, refreshes Contacts and Service Request Contacts, notifies and Back(). OnFailure displays form error. Cancel resets form and Back(). Save DisplayMode depends on form.Valid.
- Two screenshots verify successful persisted name edit (TEST edit Tenant), refreshed request-contact display, then restoration to TEST Tenant, each with Contact saved banner. Phone/email edits, Cancel discard and failure handling remain untested.
- Gallery TemplateSize 210 and edit button Y 160/Height 36 were supplied to avoid text overlap; screenshot shows edit button below contact text.
- This edits the shared person, not per-request roles. In-app creation/linking of existing or new Contacts, editing request roles/priority/instructions, authority and billing records, and property/occupancy modeling remain pending.

## Studio follow-up — request relationship editing
- Supplied RequestContactEditScreen with frmRequestContactEdit bound to Service Request Contacts and varRequestContactToEdit; fields Roles, Contact Priority, Contact Instructions. Row button btnEditRequestRoles captures ThisItem, calls EditForm and navigates.
- Supplied Save/Cancel and form success/failure handlers. Save submits relationship form; OnSuccess refreshes relationship source, notifies and returns.
- User screenshots verify TEST Tenant instructions changed to include an edit-test suffix, then restored to original text in queue display. Tenant's three roles remain displayed; landlord row remains unchanged.
- Both Edit Person and Edit Request Roles buttons render separately below each contact's details.
- This verifies relationship instruction save/refresh/restoration. Actual Roles or Contact Priority changes, Cancel discard, failure handling and cross-request shared-person behavior remain untested.
- Next functional slice: link an existing Contact to a selected SR from RouteDesk, with duplicate relationship prevention and optional new-person flow. No implementation of this next slice is claimed.

## Studio follow-up — add existing contact and duplicate safeguard
- User accepted current partial light/dark theme and layout as sufficient for now. Theme palette and session toggle were supplied; screenshot showed dark surfaces, then fixed label/separator color guidance was supplied. Full dark-mode contrast coverage and persistent preference are not verified.
- Reused RequestContactEditScreen/form for NewForm relationship creation. Added Service Request Contact Name, Service Request and Contact cards. Add Contact captures selected SR as varRequestForContact, blanks relationship edit variable, invokes NewForm and navigates.
- Corrected request combo DefaultSelectedItems to table values in both If branches: [varRequestForContact] for new, [Parent.Default] otherwise. Screenshot verifies TEST-CONTACT-001 prefilled read-only on new form.
- Contact combo instructed renamed cmbRequestContactPerson, editable for new links and view-only during relationship edits.
- Primary name card Update instructed to generate SR number plus selected Contact.Full Name for new links, retaining Self.Default on edit; card hidden.
- Save checks form validity, refreshes relationships and checks existing same-request/same-contact lookup before SubmitForm for New mode. Existing mode submits form directly. Duplicate detection uses scalar srNumber and selected Contact GUID (Selected.Contact).
- User confirmed duplicate rejection test for TEST Tenant on TEST-CONTACT-001 as correct. No successful new-link creation through this form has yet been observed.
- Duplicate prevention is app-level only; concurrent-create database uniqueness remains pending. Related-query delegation/runtime completeness also remains unverified. Cancel and edit behavior after adding new cards should be regression-tested.

## Studio follow-up — successful existing-person link
- User explicitly confirmed three contacts listed on TEST-CONTACT-001 with alternate last after the successful-add test.
- Guided test used TEST Alternate with Alternate Contact role, Contact Priority 3 and TEST ONLY backup-contact instructions; confirmation establishes successful creation/display and expected ordering, though exact persisted column values/generated primary name were not separately inspected.
- Existing-person link success and duplicate rejection have now both been user-verified. New person was created via Dataverse table data, not through RouteDesk.
- Next slice remains in-app creation of a new Contact followed by explicit request linking, keeping shared-person creation separate from relationship save and handling cancellation without silent duplicate people.

## End-of-session checkpoint — in-app new person flow
- Added New Person action on RequestContactEditScreen using varCreatingContactForRequest = true, blank varContactToEdit, NewForm(frmContactEdit), navigation to ContactEditScreen.
- Supplied person-form OnSuccess sets varContactToEdit from LastSubmit, refreshes Contacts/relationships, provides creation-specific instruction, clears creation flag and Back() to relationship form. Existing-person edit sets flag false; Cancel resets form, clears flag and returns.
- Person creation and relationship linking are explicit separate saves. User was instructed to create TEST New Person, return and select it, assign Alternate Contact / priority 4, then save. User reported success for this flow. Detailed screenshot/four-row count was not separately supplied.
- Creating person then cancelling relationship intentionally leaves reusable Contact record. Contact selection remains manual after create; auto-selection and person duplicate matching are not implemented.
- Verified during session: relationship display/isolation; edit shared person name and restore; edit relationship instructions and restore; duplicate link rejection; successful third-contact linking/order; user-reported in-app create-and-link success.
- Not independently tested: phone/email edits or call actions, changed Roles/priority persistence, Cancel discard, submit failures, concurrent duplicate enforcement, permissions/security, full theme coverage, live solution export/publish.
- Resume here: polish new-person selection/search and duplicate-person checks, then plan property/unit/occupancy relationships and explicit authorization/billing facts. Current per-request roles do not implement the full landlord/tenant property model.
- No further UI steps requested tonight. Current Studio remains authoritative; this document records user-observed tests and supplied formulas, not an exported deployable app.

## Location model setup — 2026-11-08
- User environment-wide table searches showed Document Location, Geolocation Record, unrelated Property metadata tables and website Site (powerpagesite), with no suitable service-property table in those results.
- User confirmed creation of Service Location / Service Locations, primary name Service Location Name, then completion of supplied address columns and publish instruction. Supplied columns: Street Address (text 250 required), Address Line 2 (text 250 optional), Unit / Suite (text 100 optional), City and State / Province (text 100 required), Postal Code (text 20 required), Country (text 100 required), Location Instructions (plain multiline optional).
- Design: separate serviceable unit/address per location; optional future parent-property grouping. Keep address line 2 distinct from unit identifier.
- User reported Location Contact setup saved after supplied table/column instructions. Table: Location Contact / Location Contacts, primary Location Contact Name, user/team ownership, attachments off. Supplied required Service Location and Contact lookups, required multi-select Roles, optional Effective From/To (date-only behavior), Contact Priority integer minimum 1 and plain multiline Contact Instructions.
- Roles instruction: reuse existing global request-contact choice if available (Requester acceptable); otherwise location roles Owner/Landlord, Tenant/Occupant, Property Manager, Scheduling, Access, Repair Approval, Billing and Alternate. Actual reuse vs local choice and numeric values have not been inspected.
- Effective To specified inclusive; blank boundaries unspecified. Date validity/current-filter enforcement is not yet implemented. End-date occupancy relationships instead of deleting; past SR contact links remain separate.
- These are user-reported Studio setup results, not exported/live metadata inspection. Exact schema names, column requiredness/behavior and final Location Contact publish are not independently verified.
- Next: optional Service Location lookup on Service Request, synthetic property/unit data and location-contact rows, then UI/current-date validation. No SR location link, populated location test, automatic contact copying or historical migration is yet verified.

## Location test follow-up — 2026-11-08
- User reported completing optional Service Request.Service Location lookup setup and synthetic test data: TEST PROPERTY – Unit 2 plus landlord/tenant Location Contacts. Supplied dates start November 8, 2026 with no end dates; these relationship fields have not been separately inspected.
- Screenshot confirms TEST-CONTACT-001 displays "Linked location: TEST PROPERTY – Unit 2" through galServiceRequests.Selected.Service Location.Service Location Name. Original synthetic Service Address remains intact.
- Added/refresh data sources instructed: Service Requests, Service Locations and Location Contacts. No current-location-contact query has yet been observed.
- Latest contact panel screenshot shows request tenant roles Tenant / Occupant and Access Contact (Scheduling Contact no longer visible); do not assume current roles exactly match earlier test setup.
- Next UI guidance: separate read-only LocationContactsScreen with effective-date filtering, keeping location defaults distinct from request contacts. No automatic copying or migration introduced.

## Current location contacts verified — 2026-11-08
- Location Contacts button initially failed to receive clicks inside request detail form. Moving it outside the form enabled diagnostic Notify; original Set(varSelectedServiceLocation, galServiceRequests.Selected.Service Location)/Navigate restored.
- LocationContactsScreen heading correctly shows selected service location; unfiltered Location Contacts gallery showed landlord and tenant but initial display-name ID filter failed.
- Column screenshot confirms Service Location primary GUID: schema cr746_ServiceLocationId, logical cr746_servicelocationid. Display name Service Location was not recognized as ID in Canvas expressions; use confirmed logical name.
- Diagnostic row/selected GUIDs matched for both test relationships. Direct record equality had returned empty; no duplicate-location issue was evidenced.
- Final screenshot verifies filtered results with TEST Tenant first and TEST Landlord second. Query:
```powerfx
With(
    {
        locationId: varSelectedServiceLocation.cr746_servicelocationid,
        asOfDate: Today()
    },
    Sort(
        Filter(
            'Location Contacts',
            'Service Location'.cr746_servicelocationid = locationId &&
            (IsBlank('Effective From') || 'Effective From' <= asOfDate) &&
            (IsBlank('Effective To') || 'Effective To' >= asOfDate)
        ),
        'Contact Priority',
        SortOrder.Ascending
    )
)
```
- Current query works for test data; date boundary/expired/future relationship exclusion and different-location isolation still require explicit tests. Delegation/production-scale completeness not verified.
- Temporary GUID diagnostic label still visible in latest screenshot; removal instructed next. No location-contact edit/end-date UI or automatic request-contact inheritance yet implemented.

## Location contact edit checkpoint — 2026-11-09
- User screenshot previously verified expired test tenant excluded from current contacts. Clearing end date/restoring tenant was instructed but not confirmed; latest current view still shows only landlord. Do not claim date restoration verified.
- User confirmed reconstructed LocationContactEditScreen paYAML imported. Form frmLocationContactEdit bound to Location Contacts / varLocationContactToEdit; generated cards for Roles, Contact Priority, Contact Instructions, Effective From and Effective To were instructed added through Studio.
- Gallery row button btnEditLocationRoles sets varLocationContactToEdit = ThisItem, EditForm and Navigate. Button outside any form.
- Save uses form Updates to reject Effective To earlier than Effective From, otherwise SubmitForm. OnSuccess stores LastSubmit, refreshes Location Contacts, notifies and Back. Cancel resets and Back; OnFailure reports error.
- Screenshots verify landlord instruction edit-test suffix saved and displayed after return, then original instructions restored with success banner. Invalid date rejection, Cancel discard and failure path remain untested.
- Next implementation: Current / All History selector on LocationContactsScreen to reach end-dated relationships. Historical view must retain selected-location GUID filter and omit date filtering only. No history selector implementation verified yet.

## Bedtime checkpoint — 2026-11-09; resume morning November 10
User has about one hour before work. Prioritize finishing the current date/history slice; avoid expanding schema.

### Dispatch layout
- User supplied current DispatchQueueScreen YAML; original preserved at ui/dispatch-queue-before-cleanup-2026-11-09.pa.yaml.
- Layout v1/v2 had overlap. Latest ui/dispatch-queue-layout-v3-2026-11-09.pa.yaml uses independent 22% queue / 38% overview / 40% contacts anchors.
- Screenshot verifies separated columns, readable complaint, quieter separate Edit Person/Edit Request Roles actions, full-height contact list. Original frmRequestDetails retained hidden; conDQOverview displays read-only summary. Existing triage panel and action/query formulas retained in proposals.
- Location Contacts button remained hidden behind overview: Bring to front instructed, not yet confirmed. Post-redesign action regression tests remain pending. No app publication/export confirmed.

### Location history
- All History screenshot shows landlord and ended tenant; current view previously showed landlord only. Selector query preserves selected-location GUID match while removing date conditions for All History.
- In-app tenant end-date clearing blocked because picker did not readily accept blank.
- Supplied clear pattern for Effective To:
  - dpLocationEffectiveTo.DefaultDate = If(varClearLocationEffectiveTo, Blank(), Parent.Default)
  - icoLocationEffectiveToReset.OnSelect = Set(varClearLocationEffectiveTo, true); Reset(dpLocationEffectiveTo)
  - dpLocationEffectiveTo.OnChange = If(!IsBlank(Self.SelectedDate), Set(varClearLocationEffectiveTo, false))
  - Screen OnVisible: Set(varClearLocationEffectiveTo, false) before existing EditForm.
- Fixed scope instruction: Self.SelectedDate belongs on picker OnChange, never reset icon OnSelect.
- Latest user error: Effective To_DataCard2.Update had original generated DateTime expression AND new If expression appended, causing Expected operator.
- Last supplied replacement, NOT yet confirmed applied:
```powerfx
If(
    varClearLocationEffectiveTo ||
    IsBlank(dpLocationEffectiveTo.SelectedDate),
    Blank(),
    dpLocationEffectiveTo.SelectedDate
)
```
- Original generated Update referenced HourValue4/MinuteValue4. This suggests date/time form configuration; actual Effective To column format AND behavior must be inspected, not inferred. Intended contract is Date Only; do not silently change metadata or discard meaningful timestamps before inspecting. Effective From likewise requires inspection.
- Successful persisted blank/save/reopen/current return remains unverified. Date validation rejection, cancel discard, future start/boundary cases remain pending.

### One-hour morning run
1. 0–15 min: clear remaining formula errors; inspect Effective From/To format+behavior, reconcile intended Date Only contract.
2. 15–30 min: clear test tenant Effective To, save/reopen to prove blank persisted; Current includes tenant, All History retains both; end-date then restore with valid test dates; ensure existing SR contacts unaffected.
3. 30–40 min: verify end-before-start warning prevents save; Cancel discards; label Current/Ended/Upcoming only if time allows.
4. 40–50 min: bring Location Contacts button above overview; smoke-test review/triage, location navigation, Edit Person and Edit Request Roles on synthetic data, plus theme toggle.
5. 50–60 min: save app, record observed outcomes, capture current screen source/export if available. Leave a precise checkpoint.
Do not assume proposed formulas are runtime verified. No new portal/route/inventory features before this slice is stable.

## Date-clearing fix verified — 2026-11-10
- Inspected user-supplied LocationContactEditScreen YAML. Actual date controls are modern DatePicker@0.0.46, with SelectedDate (not classic DefaultDate).
- Root difference: icoLocationEffectiveFromReset explicitly had DisplayMode.View; To reset icon did not. Screen OnVisible initialized only To flag. Both picker SelectedDate expressions were Parent.Default.
- Supplied correction: From reset icon DisplayMode.Edit; initialize both varClearLocationEffectiveFrom and varClearLocationEffectiveTo to false on screen entry; each picker SelectedDate = If(its clear flag, Blank(), Parent.Default).
- Existing reset icon OnSelect sets corresponding clear flag true and Reset(picker); picker OnChange clears corresponding flag when selected date is nonblank. Each card Update returns Blank when flagged or picker blank, otherwise SelectedDate. From tooltip corrected.
- User reported "it works" following Clear From / Save / reopen instruction. Screenshot confirms Current view now displays TEST Tenant then TEST Landlord. Exact saved null values were not independently queried.
- Prior classic DefaultDate instructions are superseded by these inspected modern-control properties.
- Date cards still have DateTimeEdit variants and hour/minute controls; actual Dataverse date format/behavior remains uninspected. Do not claim Date Only metadata verified.
- Remaining morning checks: end-before-start rejection, Cancel discard, request-contact isolation after location changes, dispatch action/navigation regression and app save/source capture. Dispatch v3 screenshot verifies non-overlapping columns; Location Contacts button bring-to-front and action retests not yet confirmed.

## Date validation and Cancel test — 2026-11-10
- Screenshot verifies From Nov 10, 2026 / To Nov 8, 2026 is rejected with "Effective To cannot be before Effective From." Edit screen remains open. Instructions contain temporary --edit suffix in that unsaved form.
- Subsequent screenshot following test instructions shows Current list with both contacts and original tenant instructions without suffix, consistent with Cancel discarding edits. Reopened form values were not separately shown.
- Clear/save, current/history display, invalid-range rejection and Cancel/list restoration now observed. Database date behavior remains uninspected; generated hour/minute controls remain visible.
- Next: smoke-test cleaned dispatch v3 actions using synthetic request; verify Location Contacts button stacking, Review/Triage, Edit Person, Edit Request Roles and route planner navigation; save app after checks.

## Morning verification complete — 2026-11-10
- After navigation smoke-test instructions, user confirmed "everything is working": Location Contacts, Edit Person, Edit Request Roles, Review / Triage and Territory & Route Planner navigation on synthetic request.
- User clarified screen responsibilities: Location Contacts offers Edit Location Roles; shared Edit Person is currently on Dispatch Queue. Adding shared person edit on location screen is optional future usability work, not implemented.
- Current slice: request contacts, shared-person editing/creation, request relationship links/editing, location lookup, date-filtered location contacts/history, location relationship editing, clear dates, invalid-range prevention and Cancel checks have user-observed test evidence.
- Dispatch v3 screenshot demonstrates separated queue/overview/contact columns. Navigation regression now user-confirmed; full responsive/theme/performance coverage not claimed.
- Save app was instructed; user did not explicitly report save/publish/export, so those remain unverified. No production-readiness or deployment claim.
- Remaining: actual date column behavior inspection; date-only UI cleanup if appropriate; location-contact add flow and location creation/editing UI; explicit approval/payment evidence; database uniqueness/security; operational route readiness/delegation and successful draft-stop tests; fresh solution export comparison.
