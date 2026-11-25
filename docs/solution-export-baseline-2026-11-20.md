# ARCOM OPS HUB — November 20 export history (v1.0.0.8 through v1.0.0.10)

**Latest inspected package is now [version 1.0.0.11 (Nov 25)](solution-export-baseline-2026-11-25.md).** Preserve the earlier checkpoints below as historical evidence; their “latest” wording was true at the time, not current.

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

---

## Updated baseline: 1.0.0.9 (subsequent user export)

**Supersedes the 1.0.0.8 package as the newest inspected solution snapshot.** The previous section's missing-RouteDesk-Canvas observation applies **only to 1.0.0.8**; the user added the existing RouteDesk Canvas app to ARCOM OPS HUB and exported again.

### Verified package structure

- 32 Dataverse entity definitions, 9 cloud-flow JSON definitions.
- **4 apps**: **2 Canvas** (`FieldDesk`, `RouteDesk`) and **2 model-driven** (`RouteDesk`, `PartsDesk`).
- 1 custom BlueFolder connector; **3** connection references (two BlueFolder, one Dataverse; the problematic `...e233c` reference is not in the exported set).
- RouteDesk Canvas `.msapp` contains **13 screens** plus app source and navigation components. Screen list: `DispatchQueueScreen`, `RoutePlanningScreen`, `ContactEditScreen`, `RequestContactEditScreen`, `LocationContactsScreen`, `LocationContactEditScreen`, `ZoneEditScreen`, `TerritoryEditScreen`, `TechnicianZoneAssignmentEditScreen`, `FleetScreen`, `OpsSettingsScreen`, `DashboardScreen`, `DispatchBoardScreen`.
- RouteDesk source `Header.json` reports last saved **2026-11-18 21:56:08 UTC** (as represented in the file); `Properties.json` reports `ParserErrorCount: 0`, `BindingErrorCount: 0`. These are package metadata, **not evidence of runtime success**.
- **Incomplete integration restore:** `solution.xml` still lists omitted `RouteDesk – Resolve Service Location` as a dependency of both `RouteDesk - Sync BlueFolder Service Requests` and `RouteDesk – Test Location Resolver`. This solution export is a useful snapshot but **not yet certified self-contained or import-tested**. Other listed Microsoft/package dependencies may be provided by a target environment.

### Confirmed exported Canvas-vs-repository drift

| RouteDesk source | Exported source | GitHub main after merged PR #12 | Decision |
|---|---|---|---|
| `DispatchQueueScreen` | 2,628 lines; no `Waiting Parts (BF)` option and no `ORDER PARTS(Scheduled)` filter branch | 2,638 lines; includes transitional `Waiting Parts (BF)` branch and extra Ready exclusions | **Apply only the reviewed queue delta in Studio**, then test; do not wholesale replace screen |
| `RoutePlanningScreen` | 2,040 lines; `btnRDPublishAppointments` / `Patch(Assignments, Defaults(Assignments), ...)` present | 2,037 lines; same key publisher controls | Preserve published logic; inspect deviations before code replacement |
| `DispatchBoardScreen` | 447 lines | 461 lines | Preserve live version; compare before replacing |
| `DashboardScreen` | 1,009 lines | 1,029 lines | Preserve live version; compare before replacing |
| `cmpOpsNavigation` | 476 lines | 489 lines | Preserve live version; compare before replacing |

The different line counts show source differences but **do not by themselves establish a behavioral regression**. One material missing feature is directly verified: the queue Waiting Parts (BF) option merged on November 20 was not yet in the November 18 saved Canvas app. Repository source remains a development artifact; live tenant Studio must be changed deliberately and validated.

### Safe next RouteDesk milestone

1. Keep the original `1.0.0.9` ZIP out of Git; it is the pre-change source/schema snapshot. No secrets should be committed.
2. In a development copy of RouteDesk Canvas or after preserving an `.msapp` backup, apply the small **merged PR #12 queue filter** change through Power Apps Studio, not a full YAML screen overwrite.
3. In Studio, verify the `Waiting Parts (BF)` filter includes both BF statuses, the Ready view excludes disallowed states, and existing contact/triage/route/board behavior still works.
4. Only after validating the UI, continue **Issue #13** (centralized readiness + repeat-safe single-tech publish) against the existing Dataverse schema. Keep connector authentication/omitted location-resolver recovery as a separately tracked integration issue.

**Verification performed:** Offline inspection of uploaded `ARCOMOPSHUB_1_0_0_9.zip` and GitHub main source. No Power Apps Studio changes, import, execution, database writes, production promotion, or full-file equality proof.


---

## Latest baseline: 1.0.0.10 (user export, 2026-11-20)

**Supersedes 1.0.0.9 for package inventory and packaging/dependency findings.** The prior two export sections remain as historical checkpoints, not statements about the latest package.

### Exact offline comparison, 1.0.0.9 -> 1.0.0.10

- **32 Dataverse tables, 4 apps (RouteDesk and FieldDesk Canvas; RouteDesk and PartsDesk model-driven), 1 custom BlueFolder connector, unchanged.**
- **9 -> 10 flows:** added `Workflows/RouteDeskResolveServiceLocation-1E818406-E8DE-F111-84E7-7CED8D717FA5.json`. This is the same resolver previously omitted from v1.0.0.9; no other flow JSON or connector files changed.
- **3 -> 4 connection references:** new BlueFolder reference `new_sharedarcom5farcom20bluefolder5f2d81993debef5bfd_27ac4`. Existing `..._59082` and `..._b71e5` references and Dataverse reference remain; the older troublesome `...e233c` reference is not exported.
- `solution.xml` no longer lists the **two missing resolver-flow dependencies** previously attached to `RouteDesk - Sync BlueFolder Service Requests` and `RouteDesk – Test Location Resolver`. Seven other missing-dependency entries remain, pointing to managed/system components (model-driven app resources/settings and Account/Contact/SystemUser) rather than that custom resolver. Do not claim clean-environment importability without a restore test.
- **Both Canvas `.msapp` ZIP entries are byte-for-byte identical** to 1.0.0.9. The entire RouteDesk app, including its `DispatchQueueScreen` and dropdown formulas, was not updated by this export. In particular `Waiting Parts (BF)` from merged PR #12 is **still absent in the exported app**.
- Only `solution.xml`, `customizations.xml` and the newly added resolver flow definition differ between the two top-level ZIP packages.
- Resolver's `GET_Customer_Location` action is packaged against a BlueFolder custom-connector connection reference; **this does not establish live authorization**. The earlier user-reported Unauthorized run remains a separate, unverified runtime issue.

### Next checkpoint

1. **Preserve 1.0.0.10 as the better development baseline** (still not a full environment/Dataverse-data backup and not import-tested).
2. In the existing RouteDesk Canvas app in the dev tenant, apply **only PR #12's targeted queue filter / Ready safeguards**, with pre-change app backup or solution export; preserve all other screen formulas.
3. Test dropdown views `Waiting Parts (BF)`, `Ready to Schedule`, existing triage, queue refresh, and navigation, using known SRs and statuses; distinguish source-status filter from inventory/van readiness.
4. Continue Issue #13 with the existing Dataverse schema once the UI delta is verified; don't let BlueFolder flow authentication block the native RouteDesk milestone.
5. Track live resolver authentication/import validation independently as a known outstanding integration gate.

**Verification boundary:** Direct offline ZIP/XML/JSON inspection, with byte equality of the Canvas app packages; no Power Apps Studio changes, runtime auth tests, Dataverse mutations, clean-target import, or published app validation.
