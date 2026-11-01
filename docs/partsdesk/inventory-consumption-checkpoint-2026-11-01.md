# PartsDesk inventory allocation and FieldDesk consumption checkpoint — 2026-11-01

**Status:** Verified controlled tenant test; not production-ready. Live Power Automate/Dataverse is authoritative until a fresh solution export is unpacked and compared.

## Proven flow: `PartsDesk - Process Part Disposition`

A FieldDesk `Used` Part Disposition modification triggers a Dataverse flow. The tested action path is:

1. `TRIGGER - Part Disposition Changed` — Dataverse row added/modified/deleted trigger; actual trigger filters/event configuration should be rechecked from a fresh export.
2. `CHECK - Disposition Is Used` — Used choice value **886400000**.
3. `FIND - Lines Matching Service Material` — Part Request Lines filtered by `_cr746_servicematerial_value` matching disposition Service Material. Use a single `concat()` expression to retain the space after OData `eq`. Do not set Row count to 1.
4. `LOOP - Matching Part Request Lines`.
5. `GET - Parent Part Request`.
6. `CHECK - Same Service Request` — match parent request SR against disposition SR.
7. `FIND - Stock Allocations for Request Line` — lookup `_cr746_partrequestline_value` against current line `arcom_partrequestlinesid`.
8. `DEBUG - Matching Allocation Details` — `first(body('FIND_-_Stock_Allocations_for_Request_Line')?['value'])` (temporary diagnostic).
9. `CHECK - Exactly One Allocation` — `length(body('FIND_-_Stock_Allocations_for_Request_Line')?['value']) = 1`. Temporary safety gate; multiple lots per line must eventually be supported.
10. `CHECK - Allocation Is Issued` — `cr746_allocationstatus = 151650001`.
11. `DEBUG - Ready to Consume` — temporary diagnostic.
12. `UPDATE - Mark Allocation Consumed` — update matching `cr746_stockallocationsid`, set Allocation Status **Consumed** (`151650003`), leave other fields unchanged.

**Concurrency:** trigger concurrency control configured with degree of parallelism **1**. Serializes runs of this flow, not cross-flow/user changes. Current Issued check is sequential duplicate protection, not an atomic compare-and-swap.

## Verified Dataverse metadata

| Table / field | Logical name or choice value | Evidence |
|---|---|---|
| Part Request Lines primary ID | `arcom_partrequestlinesid` | Tenant column screenshot |
| Part Request Lines → Service Material lookup | `cr746_servicematerial` / OData `_cr746_servicematerial_value` | Tenant and successful run |
| Stock Allocations → Part Request Line lookup | `cr746_partrequestline` / OData `_cr746_partrequestline_value` | Tenant and successful run |
| Stock Allocations primary ID | `cr746_stockallocationsid` | Dataverse output |
| Stock Allocations Allocation Status | `cr746_allocationstatus` | Dataverse output |
| Stock Allocations quantity | `cr746_quantityallocated` | Dataverse output |
| Stock Allocations → Inventory Lot | OData `_cr746_inventorylot_value` | Dataverse output |
| Inventory Lots Quantity Received | `cr746_quantityreceived` | Tenant column screenshot |
| Part Dispositions disposition choices | Used `886400000`; Not Used `886400001`; DOA / Damaged `886400002`; Returned `886400003` | Tenant screenshot |
| Allocation Status choices | Reserved `151650000`; Issued `151650001`; Released `151650002`; Consumed `151650003`; Returned `151650004`; Scrapped `151650005` | Tenant screenshot |

## Controlled test results

Fixture: SR **#103548**, part **PUMP-WATER / W11396717**, allocation **ALLOC-TEST-001**, lot **LOT-TEST-001**. Allocation quantity **1**, lot Quantity Received **5**, purchase unit cost **$42.50**. Allocation was manually set Issued and later linked to the lot.

- **PASS:** Read-only matching query found one allocation; debug displayed `READY TO CONSUME | Allocation: ALLOC-TEST-001 | Quantity: 1`.
- **PASS:** First update returned allocation status `Consumed` (`151650003`), quantity 1, original Part Request Line and Inventory Lot links preserved.
- **PASS:** Repeating the disposition modification yielded `CHECK - Allocation Is Issued = false`; consumption update was **Skipped**. `ActionConditionFailed` on the skipped action is expected.
- **PASS:** Trigger concurrency degree 1 saved.
- **NOT VERIFIED:** Post-update lot Quantity Received still 5; update did not target that table, but no independent post-run lot read was recorded.
- **NOT VERIFIED:** End-to-end purchase/invoice lot cost assignment; no automated stock balance updates or allocation issuance yet.

## Accounting and lifecycle decisions

`Quantity Received` is original lot receipt quantity, **not** a running available balance. Do not decrement it on issue or consumption. Intended available stock is derived from receipt quantity minus stock committed/removed by relevant allocation states, with returns and adjustments handled explicitly; the exact formula and lifecycle treatment remain to be designed and tested.

The consumed allocation retains the Inventory Lot link for future purchase-cost traceability. This does **not** yet implement invoicing or a full lot/run cost ledger.

## Open risks / next work

1. Flow remains **Off** during development; confirm state before use.
2. Implement Not Used → return/release with physical receipt/inspection and stock availability logic.
3. Support multiple allocations/lots for one request line and quantity >1; current exactly-one gate intentionally skips them.
4. Prevent cross-flow/user races; ensure trigger event/filter configuration and update conditions are reviewed.
5. Review corrections/reversals after a disposition changes from Used; no automatic reversal currently.
6. Remove or disable debug actions after acceptance; add clear error/no-match/multi-match handling and auditability.
7. Export fresh Power Platform solution, unpack/compare flows, canvas app and Dataverse schema; do not claim repository source matches tenant until verified.
