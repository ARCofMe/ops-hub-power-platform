# PartsDesk physical returns — verified test and workflow redesign checkpoint (2026-11-02)

**State:** Pause before Step 169. **Do not implement the old Step 169 blindly without checking this document.** Live Power Apps/Dataverse/Power Automate remains authoritative; no fresh solution export was performed. This document records conversation-confirmed tenant results and proposed changes, not deployed repository code.

## Verified in live tenant

- Model-driven PartsDesk app now exposes **Stock Allocations** in navigation, and published view **PartsDesk - Pending Returns** is available.
- Stock Allocations fields added and published: **Return Received On** (datetime), **Return Received By** (lookup to Dataverse Users/systemuser), **Return Inspection Result** (choice, default None). Inspection choices: Pending Inspection 151650000, Reusable 151650001, Damaged 151650002, Incomplete 151650003.
- **PartsDesk - Confirm Physical Return** is an instant flow with Dataverse **When a row is selected** on Stock Allocations; user-facing Yes/No input **Physical Return Confirmed**.
- Guards: allocation status Return Pending 151650006; explicit Yes; inspection Reusable 151650001; receipt not previously recorded; employee lookup must return exactly one user; timestamp and receiver must be populated before final status update. Rejection branches terminate. Trigger concurrency degree 1 (only within this flow).
- **Critical identity fix:** the selected-row trigger's dynamic User ID/body fields were empty in OData filters. A *verified* trigger header **x-ms-user-id** held the caller's Microsoft Entra Object ID. In **LIST - Receiving Employee** (Dataverse Users), use filter expression:
  `concat('azureactivedirectoryobjectid eq ', triggerOutputs()?['headers']?['x-ms-user-id'])`
  Row count 1; check `length(body('LIST_-_Receiving_Employee')?['value']) = 1`. For Return Received By (Users) lookup, use `concat('systemusers(', first(body('LIST_-_Receiving_Employee')?['value'])?['systemuserid'], ')')`. Timestamp `utcNow()`. Dataverse connection run-only setting changed to **Provided by run-only user**; permissions still require production review.
- **PASS:** Controlled run from PartsDesk selected row reached successful **UPDATE - Record Physical Receipt** and **UPDATE - Confirm Reusable Return**. Dataverse screenshot independently confirmed allocation **ALLOC-RETURN-TEST-001** status **Returned** 151650004, Return Received On populated, Return Received By populated with the initiating user, inspection Reusable, quantity 1. Original **ALLOC-TEST-001** remained **Consumed** 151650003, quantity 1. Both reference **LOT-TEST-001** (Quantity Received 5). These are test records; do not interpret them as full accounting proof.
- The flow's current behavior is **Return Pending → Returned for reusable returns**, which is **now recognized as semantically incorrect** under the agreed revised workflow. Do not use in production unchanged.

## Agreed operational workflow / terminology (not yet implemented)

The technician may initiate a return before physical handoff. The office must confirm receipt and identify the receiving employee. A reusable unopened/unused part can be checked in and restocked **in one PartsDesk action**; damaged/DOA/uncertain parts take a separate quarantine path. Proposed labels:

| Intended status | Operational meaning |
| --- | --- |
| Issued | Technician holds allocated part |
| Awaiting Check-In | Technician has initiated return; office has not physically confirmed it |
| Checked In | Office has received part; inspection/disposition still pending |
| Restocked | Inspected reusable and available for allocation |
| Quarantined | DOA/damaged/uncertain; unavailable |
| Returned to Vendor | Physically sent back to supplier, not simply received from technician |
| Scrapped | Disposed with authorization |
| Consumed | Used on repair |

**Next intended Step 169:** rename existing Allocation Status choice label **Return Pending** to **Awaiting Check-In**, preserving numeric value **151650006**. **Not started**. Existing **Returned** choice value **151650004** must NOT silently be repurposed to Restocked without reviewing existing test data, dependent flows/views, and vendor return semantics. Introduce explicit statuses/transition logic deliberately. Rename the pending-returns view for clarity when appropriate. Rework **PartsDesk - Confirm Physical Return** so it does not equate receipt/restock with a vendor return. Consider receipt recording separately from disposition; avoid stamping only reusable receipts if other physical returns must also be accepted.

## Inventory accounting constraints

- Quantity Received on Inventory Lots is original supplier receipt, **not** quantity available. No automatic available/on-hand balance has been built or tested.
- Distinct issued physical parts require distinct stock accounting even for the same service request or multiple visits. User example: 5 received, one installed/consumed, another DOA, third replacement installed/consumed => 2 usable remaining, assuming all three are distinct and no restock.
- Do **not** treat a DOA/returned-to-vendor item as available. A reusable physical return restores availability only once; it is not a new supplier receipt. Avoid double-counting when a part initially used is later found defective; preserve assignment/visit and part history.
- Existing test has one Consumed allocation and a separate Returned allocation, each quantity 1. Their relationship as physical parts is test-fixture ambiguity; do not use these alone to assert a lot balance. Explicit allocation lifecycle, return lineage, lot adjustments, vendor credits/RMA and transfer accounting remain to design.

## Pause/resume checklist

1. **Start at Step 169**, only when user resumes. Rename Return Pending label to Awaiting Check-In (151650006) in the live Dataverse choice, save/publish; verify flows compare numeric values.
2. Design/implement new Checked In / Restocked / Quarantined / Returned to Vendor statuses and update confirmation flow's semantics before production use. Consider disabling the existing successful but semantically outdated flow until corrected.
3. Ensure parts returned physically but damaged can be checked in without being marked reusable; preserve audit and prevent premature availability.
4. Design availability from receipt, allocation, adjustment, and return outcomes; verify on fixtures before automating stock balances.
5. Export/unpack fresh solution and compare with GitHub; tenant changes described here are **not** source-controlled flow/schema changes yet. Review authorization, concurrent edits across flows, and full test matrix.

Related existing documentation: `docs/partsdesk/inventory-consumption-checkpoint-2026-11-01.md`. Its old 'Return Pending/Returned' lifecycle wording is superseded by the decisions above; its verified consumption test remains valid.

---

## Update — 2026-11-03 (supersedes old Step 169 pause instructions above)

**Tenant work reported configured/saved, not re-exported or independently tested:**

- Allocation Status choice labels/values now: Reserved 151650000; Issued 151650001; Released 151650002; Consumed 151650003; Returned to Vendor 151650004; Scrapped 151650005; Awaiting Check-In 151650006; Checked In 151650007; Restocked 151650008; Quarantined 151650009. Thus the earlier proposed rename/status creation steps have been performed.
- Reusable return path was retested with `ALLOC-RESTOCK-TEST-001`: physical receipt timestamp/employee and **Restocked** status confirmed. This replaces the earlier semantically incorrect Returned status for reusable receipts. This does **not** verify inventory availability accounting.
- Damaged branch built with inspection result 151650002, no-prior-receipt guard, user lookup by trigger header `x-ms-user-id`, receipt timestamp/receiver update, verification conditions, and final Quarantined 151650009 update. Error/duplicate termination branches configured. **No end-to-end damaged-return test reported.**
- Incomplete branch (inspection 151650003) built with duplicate guard, user lookup, receipt timestamp/receiver update and checks. **Important structural problem:** nesting exceeded Power Automate's 8-level limit (actions reached level 9). User removed inner branch placement to save; then deleted incorrectly positioned `STOP - Incomplete Return Receiver Not Recorded` and `UPDATE - Quarantine Incomplete Return` actions that were outside their intended conditions. This path is **incomplete and untested**.
- The user agreed to redesign around **one shared physical receipt process** followed by a `Switch` on inspection result: Reusable → Restocked; Damaged/Incomplete → Quarantined; Pending Inspection → Checked In (not available for allocation). Flow should reject unknown results. Record receipt once and avoid duplicate lookup/update branches.
- **Pause point: Step 212 not started.** Proposed first action: add empty `SCOPE - Process Physical Receipt` inside `CHECK - Physical Return Confirmed → If yes`, before the existing `CHECK - Return Inspection Is Reusable`. Preserve existing working path until shared replacement is built and tested.
- **Keep flow disabled** during refactor, confirm actual live enabled state before editing/testing. Do not assume prior conversation configuration equals deployed or running state. Recheck current designer structure and action dependencies before moving/deleting.
- **Safety/consistency:** A receipt timestamp may already have been written before a later guard fails; Terminate does not roll back Dataverse updates. Refactor must plan idempotent retries, concurrency, audit, and recovery. Stock availability restoration and quarantine exclusion remain unimplemented/untested.

**Related FieldDesk checkpoint:** [waiver-checkpoint-2026-11-03.md](../fielddesk/waiver-checkpoint-2026-11-03.md).
