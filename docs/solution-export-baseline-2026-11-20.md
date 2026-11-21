# ARCOM OPS HUB 1.0.0.8 — exported solution checkpoint (2026-11-20)

**Evidence:** Manually inspected user-provided unmanaged Power Platform solution ZIP, version `1.0.0.8`. This is a **package contents inventory**, not a verified live Power Apps/Dataverse state or clean-environment restore test. Do not store raw solution exports, connector credentials, or sensitive flow configuration in source control.

## Verified packaged inventory

| Component | Export contents |
|---|---|
| Dataverse tables | 32, including Account/Contact/SystemUser |
| Cloud flows | 9 |
| Apps | 3: FieldDesk Canvas; RouteDesk and PartsDesk model-driven |
| FieldDesk | 19 Canvas screens in `.msapp`, including Today, Job Detail, Visit Completion, Waiver, Photos, Parts, Truck Stock and Vehicle |
| Custom connectors | 1, ARCoM BlueFolder |
| Connection references | 3: two BlueFolder, one Dataverse |
| Global choices | 1: `arcom_phototype` |

**Critical source/package distinction:** The exported solution contains **no RouteDesk Canvas app**, therefore none of the repository's `DispatchQueueScreen`, `RoutePlanningScreen` or `DispatchBoardScreen` Canvas YAML. These screens exist in GitHub **source**, but this export does not establish whether they are present in a different tenant app/solution, nor whether any Studio version matches the repository. The exported RouteDesk app is **model-driven**. Locate the actual RouteDesk Canvas app (if one exists) before applying or publishing the repository's reconstructed screen source.

## Incomplete flow dependency / backup boundary

`solution.xml` reports `RouteDesk – Resolve Service Location` as a missing required process used by **both**:
- `RouteDesk - Sync BlueFolder Service Requests`
- `RouteDesk – Test Location Resolver`

That resolver was omitted while working around an export failure associated with connection reference `ARCOMOPSHUB-e233c`. The connector exported alone; a connector plus that reference failed. After switching its `Get Customer Location` action to an existing BlueFolder connection reference, the user reported an Unauthorized flow run. **Do not interpret this ZIP as a complete restore package or a healthy BlueFolder runtime.** Resolve integration packaging/auth separately; do not block native UI work or delete the old flow/reference without a verified replacement.

This solution export contains schema/configuration **not Dataverse table rows**.

## Existing Dataverse schema relevant to Issue #13

- **Service Requests** (`arcom_servicerequest`): `cr746_dispatchstage`, `cr746_triagestatus`, `arcom_bluefolderstatus`, `cr746_servicelocation`; alternate key on BlueFolder SR ID.
- **Assignments** (`arcom_assignment`): Service Request and Technician lookups, appointment start/end/window, route order, Assignment Name; alternate key on BlueFolder Assignment ID. **No standalone `PublishKey` attribute**. The GitHub publisher currently places its draft key in `Assignment Name`; this is not by itself a verified atomic uniqueness guarantee.
- **Readiness Blockers** (`cr746_readinessblocker`): SR lookup, category, status, responsible department, notes.
- **Part Request Lines** (`arcom_partrequestlines`): part status/quantity, parent request and `cr746_servicematerial` lookup.
- **Stock Allocations** (`cr746_stockallocations`): part request line, SR, tech, inventory lot, allocated quantity and allocation status.
- **Visits** (`arcom_visit`): Assignment/SR/Technician links, actual timestamps and return-visit flag.
- **Service Locations** (`cr746_servicelocation`): BlueFolder location ID, address, postal code, and Service Zone lookup.

Field presence is **not** evidence of live records, completed PartsDesk custody semantics, action-time readiness rules, or dispatch conflict protection.

## Recommended next build checkpoint

1. Preserve the exported ZIP outside GitHub; identify the **actual RouteDesk Canvas app**, its environment and solution membership, then compare live Studio source to repository source. Do not blindly import reconstructed YAML.
2. For Issue #13, use the existing SR / blocker / part-line / stock-allocation schema to design a read-only readiness assessment and verify a few controlled test SRs. Do not create another BlueFolder sync writer.
3. Verify the existing single-tech draft → publish → board → FieldDesk path in a dev app **before** production modifications. Next address centralized checks, scheduling overlap and durable idempotency.
4. Track the BlueFolder resolver export/authentication issue separately. A successful export is not evidence that the omitted flow is fixed.

**Verification boundary:** Offline ZIP/XML/JSON and repository source inspection only; no tenant import, flow execution, Dataverse writes or Power Fx compilation performed.
