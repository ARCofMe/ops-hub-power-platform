# FieldDesk engineering documentation

Status: **living documentation**. Current behavior is observed in Power Apps Studio and Dataverse; checked-in solution sources may lag until re-exported.

## Read in this order
1. [Workflow and ownership](workflow.md) — boundaries, visit lifecycle, parts and DOA behavior.
2. [Schema and status contract](data-contract.md) — tables, relationships, verified and unverified choice values.
3. [Verification matrix](verification.md) — completed tests, limitations, next acceptance checks.
4. [Solution synchronization](solution-sync.md) — export, compare, review and commit procedure.

## Existing source material
- [Navigation model](../fielddesk-navigation.md)
- [October 7 materials checkpoint](../materials-disposition-milestone-2026-10-07.md)
- [October 31 implementation checkpoint](../fielddesk-checkpoint-2026-10-31.md)
- [Power Apps snapshots](../../powerapps/README.md)

## Source-of-truth hierarchy
1. Live tenant Dataverse metadata and current Studio formulas for actual implementation.
2. Fresh, validated solution export.
3. Repository documentation and historical snapshots.
4. Conversation notes, which must not override current tenant or exported source.

At every stable milestone update this documentation, export solution source, and record what was actually tested. Never commit connection secrets or customer data.
