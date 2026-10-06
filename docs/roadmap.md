# Platform Roadmap

This roadmap tracks direction rather than fixed delivery dates. GitHub issues/PRs should carry implementation-level work; this document records the sequence and exit criteria.

## Current — BlueFolder projection + FieldDesk vertical slice

- BlueFolder JSON integration boundary operational.
- Service Requests and Assignments synchronize into Dataverse.
- Sync supports create-if-missing and update-existing behavior.
- Technician mapping is established.
- FieldDesk Today reads real Dataverse assignments/service requests.
- Flexible job cards are being refined.
- A real workweek dataset is available for development/testing.

### Next exit criteria

- Document and verify idempotent multi-day/workweek sync.
- Confirm assignment/service-request relationships on create and update.
- Connect FieldDesk Today to RouteDesk-provided route order.
- Preserve appointment-window display independently of route order.
- Establish repeatable solution export/source-control process.

## Stage 2 — ARCoM workflow ownership

- RouteDesk owns dispatch sequencing and route order.
- FieldDesk owns technician execution state, notes/photos/compliance and closeout workflow.
- PartsDesk owns parts-request lifecycle.
- Shared Inventory model/integration is defined.
- Cross-role attention/exception state is shared in Dataverse.

## Stage 3 — Scheduling and ARCoM-created work

- ARCoM can create customer/location/equipment/service-request records.
- Calendar/capacity service exposes feasible appointment availability.
- Website/customer booking creates appointments/service requests.
- Confirmation/reminder automation operates without BlueFolder.
- RouteDesk can dispatch ARCoM-originated work.

## Stage 4 — Inventory + operational automation

- Live inventory lookup is available to FieldDesk, PartsDesk and quoting.
- Warehouse/van stock, reservation, transfer, consumption and on-order state are modeled.
- Parts readiness can trigger dispatch/rescheduling workflows.
- Common office/technician/parts follow-ups are automated.

## Stage 5 — BlueFolder retirement

- Required historical data is migrated or retained accessibly.
- No critical workflow requires BlueFolder.
- ARCoM owns service intake, scheduling, dispatch, execution, parts/inventory coordination, closeout and follow-up.
- Reconciliation/fallback period is completed.
- BlueFolder integration can be disabled without operational loss.

## Guardrails

- Do not recreate BlueFolder-specific limitations unless they are genuine ARCoM business requirements.
- Do not place shared inventory ownership inside PartsDesk.
- Do not calculate independent route order in FieldDesk; consume dispatch state from RouteDesk.
- Do not expose customer calendar slots without capacity/feasibility rules.
- Keep external-system IDs as integration metadata, not permanent product identity.
- Favor incremental, reversible migration over a big-bang cutover.
