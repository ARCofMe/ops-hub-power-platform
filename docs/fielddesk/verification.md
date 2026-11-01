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
| Part ready -> return visit disposition | Pending | Exact Part Status choice and material mapping needed |
| Studio vs GitHub export parity | Pending | Fresh export required |
| Offline and production readiness | Pending | No acceptance test yet |

No live customer data should be added to test fixtures. Test results are historical observations, not a production certification.
