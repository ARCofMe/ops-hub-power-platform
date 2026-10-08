# Sanitization and restore guide — ARCOM OPS HUB 1.0.0.2

## Scope and provenance

Source: unmanaged Power Platform solution export `ARCOMOPSHUB_1_0_0_2.zip`, captured 2026-10-08. This repo snapshot is a **partial, extracted representation** (8 FieldDesk `.pa.yaml` screens, App, flow, custom connector, solution.xml). It is not a substitute for the original solution ZIP or a complete Power Platform CLI unpack. Preserve the original ZIP **privately**, outside the repository.

## What was scrubbed

| File | Original information | Repository representation | Why | Restoration action |
|---|---|---|---|---|
| `Workflows/BlueFolder-ManualSyncTest-*.json` → `properties.definition.actions` → `GetAssignmentList` inputs `userId` | A real BlueFolder technician/user numeric ID | `SET_BLUEFOLDER_TECHNICIAN_ID` | Operational identity; avoid publishing a live technician identifier and hard-coding it in portable source | In target environment, configure a valid BlueFolder technician ID; preferably make it an environment variable/parameter, then re-export. Do **not** use the placeholder in a running flow. |

The replacement is **intentionally not deployment-ready**. Treat this repository snapshot as reviewable source, not an importable flow definition.

## What was reviewed and deliberately retained

| Content | Reason retained | Restore considerations |
|---|---|---|
| Flow `properties.connectionReferences`, including logical names and connector-generated IDs | Power Platform **structural references**, not credentials; changing them blindly breaks component binding | Rebind/repair connections and connection references after solution import; generated IDs can differ by environment. |
| Custom connector OpenAPI `host` (`arcom-bluefolder-api.onrender.com`) and API-key **security scheme** | Public-facing service endpoint and authentication *definition*, not the secret itself | Verify target API base URL and supply a fresh secret securely in the connection UI; never commit the secret. |
| Connector `connectionparameters.json` (`securestring` input definition) | Schema describes how a user supplies a key, not its value | Create or authorize the connector connection in the destination environment. |
| Power Automate `X-MS-APIM-Tokens` expressions | Runtime expressions referring to platform-provided values; no embedded token was found | Platform recreates runtime context on connection binding. |
| Dataverse table logical names, Power Fx formulas, solution component identifiers | Necessary to understand and map the solution | Verify publisher prefix, table schemas, and dependencies during import. |

## Scan scope and limits

- Inspected all text files in the 1.0.0.2 **extracted** source package for URLs, email-like strings, UUIDs, numeric identifiers and credential-related terms. The only identified real technician numeric ID was replaced. The connector had an API-key field definition but no value. No literal password, API token, or private-key block was detected in these files.
- This is **not a guarantee** that the original ZIP, app binary, Dataverse records, environment, or future exports contain no secrets or private data. Do not publish the original ZIP without a separate audit.
- No customer records or Dataverse row exports were intentionally included in this extracted source snapshot. Static UI sample content still merits human review before making the repository public.

## Restore / recreate the working implementation

1. **Preferred full restore:** privately retrieve the original `ARCOMOPSHUB_1_0_0_2.zip` and import as an unmanaged solution into an appropriate development environment. This is the recoverable solution export, not this scrubbed source directory.
2. Verify Dataverse tables, dependencies, publisher, connector host, and flow ownership. Set up custom connector authentication with a securely stored API key; recreate connection references as needed.
3. Configure the target BlueFolder technician ID in the manual sync flow. The source-control copy uses `SET_BLUEFOLDER_TECHNICIAN_ID` and cannot run as-is.
4. Test BlueFolder assignment/material retrieval, Dataverse upsert/idempotency, and FieldDesk screens (Today, Job Detail, Notes, Photos, Parts, DOA).
5. For source-based solution maintenance, run `pac solution unpack --zipfile <private-export.zip> --folder <repo-folder> --packagetype Unmanaged` on a trusted machine, review the generated files, then commit only scrubbed artifacts.
6. If generating a new sanitized export, repeat the sensitive-data review; identifiers and fields can change.

## Verified workflow behavior at snapshot time

BlueFolder assignment and material sync; materials idempotent upsert; FieldDesk Used/Not Used/DOA disposition upsert; DOA replacement requests; cancellation of **Requested** replacement when disposition changes to Used or Not Used. Ordered/Received requests are not automatically cancelled. Reactivation of a cancelled DOA request is an open workflow issue.
