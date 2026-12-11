# ARCOM Ops Hub 1.0.0.14 export checkpoint

Source: user-provided unmanaged `ARCOMOPSHUB_1_0_0_14.zip`, inspected December 10, 2026. ZIP SHA-256: `ab6301d09b74c4adf537f08d8e733b9b9bb8b2e99d7618b226a626e2b7b9a699`.

This is a source-review snapshot. Keep the original ZIP privately for restore. The package and both embedded Canvas archives passed ZIP integrity checks. Import and live execution were outside this review.

## Included source

- 50 exported Canvas YAML files across FieldDesk and RouteDesk, with separate app directories. Editor state, media, and compiled app packages are omitted.
- 13 packaged cloud flow definitions, the BlueFolder connector JSON definitions, and the solution manifest.
- [Dataverse inventory](Dataverse/inventory.json) listing the 37 packaged table definitions, exported PartsDesk navigation entries, and purchasing columns, form counts, and view counts extracted from the customization metadata. The full customization XML, plan artifacts, and binary assets are omitted.

Two numeric BlueFolder test values were replaced with `SET_BLUEFOLDER_TECHNICIAN_ID`: a manual-sync trigger input description and the assignment-upsert test input. The test flow requires configuration before it can be run. The export-derived source is for review and cannot be imported as a solution.

## What the export establishes

- The two Canvas apps are FieldDesk and RouteDesk. RouteDesk source includes Dashboard, Profile, Settings, Dispatch Queue, Dispatch Board, Fleet, and Route Planning.
- The model-driven apps are PartsDesk and RouteDesk. Exported PartsDesk navigation includes Part Requests, Service Material, Purchase Orders, Purchase Order Lines, and Purchase Receipts. Stock Allocations is present as a table.
- Purchase Order has a form subgrid. The Purchase Order Line forms do not have a receipt subgrid in the exported metadata. The order-line-to-receipt workflow still needs a Studio check.
- The package contains 13 cloud flows and Plan Designer artifacts. No separate FieldDesk → PartsDesk → RouteDesk receipt and readiness integration flow is packaged. The plan artifacts do not establish that those flows were generated or enabled.
- Route Planning retains the same-request, same-date appointment guard. The export still contains BlueFolder-derived readiness labels in Route Planning and a BlueFolder waiting-parts view in Dispatch Queue.
- The manifest lists eight dependency entries. Clean import requires validation in a suitable target environment.

The earlier solution snapshots and standalone UI checkpoints remain useful as history. Use this directory for the exact exported Canvas source for 1.0.0.14.
