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
