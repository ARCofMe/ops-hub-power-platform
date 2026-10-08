# FieldDesk 1.0.0.2 source export checkpoint

**Exported from ARCOM OPS HUB unmanaged solution, version 1.0.0.2 (2026-10-08).**

## Verified source contents

The solution export contains:
- Canvas app `arcom_fielddesk_83286_DocumentUri.msapp`, with 8 screens: TodayScreen, JobDetailScreen, AddNoteScreen, JobPhotosScreen, CapturePhotoScreen, PartsScreen, DOAScreen, NoteViewScreen.
- BlueFolder manual sync Power Automate flow JSON, including materials retrieval and Dataverse material upsert.
- BlueFolder custom connector OpenAPI definition and connection-reference metadata.
- Solution XML / Dataverse component definitions.

**Source export SHA-256:** `f0a213cde0f26fffd9fef88a16409aecad504d2f6c7dd4a4e835b87e103bf80c`.

## Important source-control status

This commit is a **checkpoint manifest, not a complete source import**. The binary `.msapp`, full `customizations.xml`, and all unpacked `.pa.yaml` and flow JSON files are not committed here yet. The original ZIP must be preserved separately; no credential-bearing or customer-data-containing files should be committed without review.

The extracted review bundle is available in the ChatGPT conversation where the solution was exported, named `ARCOMOPSHUB_1_0_0_2_source_review.zip`. It includes the 8 screens' YAML source, app source, flow JSON, connector JSON and solution.xml. Before importing this bundle into the repo, inspect environment URLs, identifiers, literal customer/job data and secrets.

## Next steps

1. Inspect and commit reviewed unpacked `.pa.yaml` screen sources and sanitized flow/connector definitions.
2. Export and unpack the entire solution with Microsoft Power Platform CLI `pac solution unpack --zipfile <export.zip> --folder <destination> --packagetype Unmanaged` to capture Dataverse components as source.
3. Compare the committed sources against the running FieldDesk app and validate build/export reproducibility.
4. Review cancelled DOA replacement request reactivation and ordered/received exception handling.

**Never treat this checkpoint manifest as a restorable app backup; the unmanaged ZIP is the backup.**
