# FieldDesk 1.0.0.2 — sanitization and restore reference

The sanitized source package is `ARCOMOPSHUB_1_0_0_2_scrubbed_source.zip` (provided in the ChatGPT project conversation). This repository document is the permanent record of the changes. The original unmanaged export `ARCOMOPSHUB_1_0_0_2.zip` must be stored **privately**, outside GitHub, as the recovery artifact.

**The sanitized package is partial extracted source, not a complete Power Platform CLI unpack or an importable solution.**

## Removed / replaced

| Location | Change | Reason | How to restore |
|---|---|---|---|
| `solutions/ARCOMOPSHUB/Workflows/BlueFolder-ManualSyncTest-*.json`, assignment-list action's `userId` input | Replaced hard-coded numeric BlueFolder technician identifier with `SET_BLUEFOLDER_TECHNICIAN_ID` | Avoid publishing a real operational user identifier; hard-coded IDs do not transfer between environments | Set the correct BlueFolder technician ID for the target environment, ideally through a flow environment variable, and re-test. The placeholder will **not work**. |

## Reviewed and retained

- **Connection reference logical names and connector-generated IDs:** structural binding metadata, not credentials. Preserve for source comparison; during restore, repair/rebind the actual connections in Power Platform.
- **Custom connector host** `arcom-bluefolder-api.onrender.com`: service endpoint, not a secret. Check destination host on restore.
- **API-key security scheme** and `securestring` connection parameter definition: these define how to enter a secret, but contain **no actual API key**. Configure the actual key securely in the destination connector connection.
- **`X-MS-APIM-Tokens` runtime expressions:** expressions for platform-supplied context, not embedded token strings.
- **Dataverse logical names, screen formulas, solution metadata:** needed to understand and reconstruct the app; verify dependencies and publisher prefix in the target environment.

## Scope of review

The extracted source files were inspected for URLs, email-like strings, UUIDs, numeric identifiers and credential-related terms. No literal API-key value, password, access token or private-key block was found in those files. The identified hard-coded BlueFolder technician ID was replaced. The JSON files passed parsing checks.

This review does **not** guarantee the original solution ZIP, embedded binary app package, live Dataverse data, or future exports are free of secrets or personal information. Never commit the original ZIP without an independent audit. No Dataverse customer record export is included in this source snapshot.

## Restore procedure

1. Retrieve the **original unmanaged solution ZIP from private storage** for a full solution restore. Do not attempt to import the sanitized source ZIP as a Power Platform solution.
2. Import into the intended development environment; verify Dataverse tables, connection references, connector host, app and flow.
3. Recreate/authorize connector and Dataverse connections, entering API keys through the Power Platform connection UI or approved secret management, not source files.
4. Set the target BlueFolder technician ID where the snapshot uses `SET_BLUEFOLDER_TECHNICIAN_ID`.
5. Validate assignment/material sync, idempotent Dataverse upserts, FieldDesk screens, disposition upserts, and DOA replacement/cancellation.
6. For a complete source-controlled solution, run `pac solution unpack --zipfile <private-export.zip> --folder <destination> --packagetype Unmanaged`, inspect/sanitize the unpacked result and commit only reviewed files.

## Remaining workflow work

Reactivation of a previously Cancelled DOA replacement request needs defined behavior. Do not automatically cancel Ordered or Received requests when technicians change dispositions.

**Checkpoint:** 2026-10-08, solution export 1.0.0.2.
