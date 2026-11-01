# FieldDesk verification matrix

| Test | Result | Evidence/limitation |
|---|---|---|
| Start Visit creates visit and arrival time | Passed | Observed in Studio/Dataverse |
| Visit Number 2 on second assignment | Passed | SR #103745 |
| Need Parts outcome with active request | Passed | Save Visit completed |
| Completed blocked by active request | Passed | Save button state verified |
| Cancelled requests remain in history | Passed | Parts gallery |
| Historical request cannot be cancelled from new trip | Passed | Trip-scoped cancel visibility |
| DOA without replacement | Passed | Disposition, no request |
| DOA with replacement | Passed | Disposition, request and one visible line; SR #103548 |
| DOA repeat save no visible duplicate | Passed in displayed test data | Not concurrency-tested |
| Full partial-failure recovery | Pending | Simulated network/Dataverse error needed |
| Received part readiness label | Passed in controlled test | Linked Part Request Line with Part Status Received displayed PART RECEIVED on PartsScreen; does not prove automatic technician/visit assignment |
| Used disposition -> stock allocation Consumed | Passed in controlled test | SR #103548, PUMP-WATER, ALLOC-TEST-001; see [PartsDesk checkpoint](../partsdesk/inventory-consumption-checkpoint-2026-11-01.md) |\n| Duplicate Used disposition -> no repeat consumption | Passed | Allocation already Consumed; Issued condition false and update skipped |\n| Multiple allocations, return/release, quantity balance | Pending | Exactly-one allocation is a temporary safety gate; Quantity Received must remain original receipt amount |\n| Studio vs GitHub export parity | Pending | Fresh export required; current flow and schema changes are documented, not exported as source |
| Offline and production readiness | Pending | No acceptance test yet |

No live customer data should be added to test fixtures. Test results are historical observations, not a production certification.
