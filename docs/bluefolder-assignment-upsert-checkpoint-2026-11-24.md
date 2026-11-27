# BlueFolder assignment upsert — tenant test checkpoint (2026-11-24 ET)

**Evidence:** User-observed Power Automate designer configuration, run-history screenshots, and Dataverse action output JSON from the Nov 24 evening / Nov 25 UTC test session. This document records tested behavior, **not** a checked-in flow export or a fresh inspection of the complete live workflow definition. The Power Platform tenant remains authoritative for action settings, connection references, and enabled state.

## Purpose and ownership

- Flow: **INT-BF-CHILD - Upsert Assignment** (solution: ARCOM OPS HUB).
- Outcome: given one normalized BlueFolder assignment, create one Dataverse Assignment when the stable BF ID is missing, otherwise update selected BlueFolder-owned appointment fields.
- BlueFolder integration is **read-only against BlueFolder**. Dataverse is the target for the transition; RouteDesk-owned fields (for example route order, completion, and native workflow state) should not be reset by sync.
- Implementation: native Dataverse **List rows → conditional Update a row / Add a new row**. This is a lookup-based create/update, **not an atomic upsert**. An active Dataverse alternate key on `arcom_bluefolderassignmentid` was observed; concurrent writer/race/retry behavior has **not** been tested.
- Parent test flow: **INT-BF-TEST - Call Upsert Assignment**. It successfully invoked this child via **Run a Child Flow** and received a response. Preserve the test parent for regression checks.

## Trigger / response contract verified

The child presently uses **Manually trigger a flow**, which is also callable through Run a Child Flow inside the solution. It has six text inputs:

| Trigger label | Trigger expression | Meaning |
|---|---|---|
| BF Assignment ID | `triggerBody()?['text']` | Stable BF assignment ID / Dataverse external key |
| BF Start Local | `triggerBody()?['text_1']` | Eastern-local date and time, without an offset |
| BF End Local | `triggerBody()?['text_2']` | Eastern-local end date and time |
| BF Technician ID | `triggerBody()?['text_3']` | BF technician user ID; optional on update, mandatory on create |
| BF Service Request ID | `triggerBody()?['text_4']` | BF service-request ID; optional on update, mandatory on create |
| BF Appointment Window | `triggerBody()?['text_5']` | E.g. AM/PM; optional on update, mandatory on create |

Expected local input format was exercised with `2030-01-15T13:00:00`. **Raw BlueFolder API timestamp shape is not yet verified.** The calling parent must normalize source date fields before invoking this child and must not pass already-UTC values into this conversion.

The parent observed these child outputs:

```json
{
  "status": "Succeeded",
  "bfassignmentid": "TEST-INTBF-ASG-001"
}
```

Response is a **basic success acknowledgement**, not yet a structured Created/Updated/Skipped result or Dataverse GUID. Error branches terminate as Failed.

## Observed flow structure (human-readable)

```text
Manually trigger a flow (six inputs)
  CHECK - Required Inputs Missing
    true  -> FAIL - Missing Required Inputs
  DV - Find Existing Assignment (Assignments, BF assignment ID, max 2)
  FORMAT - UTC Start / FORMAT - UTC End
  CHECK - Invalid Appointment Time Range
    true  -> FAIL - Invalid Appointment Time Range
  CHECK - Exactly One Assignment Found
    If yes (one match):
      DV - Find Update Technician by BF ID (Technicians, max 2)
      DV - Find Update Service Request by BF ID (Service Requests, max 2)
      CHECK - Update References Valid
        If yes -> DV - Update Assignment Timestamps
        If no  -> FAIL - Update References Invalid
    If no (zero or multiple matches):
      DV - Find Technician by BF ID (Technicians, max 2)
      DV - Find Service Request by BF ID (Service Requests, max 2)
      DEBUG - Technician Lookup / DEBUG - Service Request Lookup
      CHECK - Creation References Valid
        If yes -> DV - Create Assignment
        If no  -> FAIL - Assignment Lookup Invalid
  Respond to a Power App or flow
    Status = Succeeded
    BFAssignmentID = BF Assignment ID
```

The create guard requires **zero** preexisting assignment matches, one matching technician, one matching SR, and nonblank technician/SR/window inputs; it rejects duplicate or ambiguous matches. The update guard rejects an unknown supplied technician and rejects a supplied SR ID that resolves to a **different** SR. If technician or SR input is omitted, the matching existing relationship is intended to remain unchanged. Blank-input behavior on the update branch has **not** been independently regression-tested.

## Dataverse mapping (tested fields)

| Target table / field | Logical name / behavior |
|---|---|
| Assignments external source key | `arcom_bluefolderassignmentid` |
| Assignment primary GUID | `arcom_assignmentid`; generated on create, preserved on update |
| Assignment display name | `arcom_assignmentname`; initially BF assignment ID |
| Appointment start / end | `arcom_appointmentstart` / `arcom_appointmentend`; UTC results of Eastern-local conversion |
| Appointment window | `arcom_appointmentwindow`; updated when supplied, preserved if blank on update |
| BF technician ID text | `arcom_technicianbluefolderid`; updates together with technician lookup |
| Technician relationship | Dataverse lookup to `arcom_technicians(<technician GUID>)` |
| Service Request relationship | Dataverse lookup to `arcom_servicerequests(<SR GUID>)`; **not overwritten on update** |
| Technician BF lookup column | `arcom_bluefolderuserid` on Technicians |
| Service Request BF lookup column | `arcom_bluefolderservicerequestid` on Service Requests |

Time conversion uses `convertToUtc(localTime, 'Eastern Standard Time', 'yyyy-MM-ddTHH:mm:ssZ')` for both start and end; the time-range guard rejects end at/before start. The Windows zone label automatically accounts for daylight saving time when supplied the correct local date, but **a DST boundary test has not been run**.

A prior import error treated Eastern wall-clock values as UTC and shifted appointment display by five hours in November. A production BF assignment was separately corrected by the new update path during development, but the **remaining historic imported rows have not been bulk-refreshed**. Do not assume all dispatch times are now repaired.

## Acceptance-test evidence

Controlled testing used a dedicated synthetic Service Request `TEST-INTBF-SR-001` and synthetic Assignment `TEST-INTBF-ASG-001`, scheduled for January 15, 2030. Existing technician lookup rows were used; no synthetic technician was created.

| Scenario | Observed result |
|---|---|
| First run with missing BF Assignment ID | Created an Assignment linked to the intended test SR and technician; AM 7 AM–noon Eastern stored as 12:00Z–17:00Z |
| Repeat same input | Existing Assignment GUID and Created On preserved; row updated rather than created anew; no duplicate created in that sequential test |
| Change AM to PM | Appointment Window became PM; 1 PM–5 PM Eastern stored as 18:00Z–22:00Z on 2030-01-15 |
| Supply same technician | Existing technician lookup and BF technician ID remained correct |
| Supply different valid technician | Relationship and BF technician ID changed to Justin Henderson; Assignment GUID and test SR link preserved |
| Supply nonexistent technician ID | Update reference validation took failure branch; Failed Terminate observed |
| Supply a different existing SR ID | Update reference validation took failure branch; Failed Terminate observed |
| Restore valid SR/technician inputs | Existing record updated successfully with same GUID, correct SR and PM values |
| Separate parent calls child | Child returned `{"status":"Succeeded","bfassignmentid":"TEST-INTBF-ASG-001"}` |

**Limits:** No verified parallel/concurrent upsert test, real BF API-to-child mapping, incomplete/malformed source payload test suite, blank optional-input regression, return-status detail, retry/backoff policy, or production promotion. Test records remain in the dev tenant pending cleanup. The synthetic January 2030 appointment is intentionally separated from current dispatch dates, but should still be removed after integration tests; retain its BF IDs in this note for targeted cleanup. No actual production flow export for the new child or test parent was committed.

## Immediate next session

1. Keep the tested child and regression-test parent unchanged. Confirm connection references and trigger/response behavior from the current solution before widening use.
2. In ARCOM OPS HUB, **create/verify** planned parent `INT-BF - Sync Tech Assignments` (manual BF Technician ID + Target Date). It is **not verified as created** at this checkpoint.
3. Call BlueFolder ListAssignments for one technician/date. Inspect a real response, especially timezone/format and field ownership, **before** mapping it to the six child inputs.
4. Ensure each related Service Request exists in Dataverse **before** invoking the assignment child; then iterate one assignment at a time initially. Related SR materials remain a subsequent separate concern.
5. Add explicit success/failure summaries and safe retry policy; evaluate whether update branch should deliberately preserve SR on mismatch or handle an authorized change.
6. Run a narrow date/technician reconciliation and refresh the stale imported appointment timestamps once source mapping is verified. Avoid parallel writers and avoid modifying native OpsHub rows without a BF source key.
7. After tests, delete synthetic assignment **before** synthetic SR, then verify no test references remain. Check for unused `FORMAT - Assignment Target URI` from the abandoned Entra HTTP attempt if still present in Studio.
8. Export a fresh sanitized unmanaged solution and compare its flow definitions with repository source; only then mark implementation as checked-in/exported. Do not commit raw tenant exports, credentials, connection secrets, or customer data.

## Deferred architectural decisions

- Native Dataverse connector selected because the Microsoft Entra HTTP PATCH approach failed with a consent/preauthorization error. Do not revisit the rejected HTTP approach casually.
- Future BlueFolder retirement requires explicit source-ownership/cutover rules; sync must never reset RouteDesk route-order/publish state, native completion, or manual override fields.
- Decide how to surface Created vs Updated (and the Dataverse row GUID) in a stronger response contract; current response returns only status and BF assignment ID.
- Sequence tests demonstrated stable identity; every update still changes Modified On/version even when values are unchanged. True no-op detection and concurrency protection remain backlog.

## November 27 follow-up

The user provided the Dataverse response for existing BlueFolder assignment `60664298`, linked to SR `104004`. The stored start and end were `2026-11-19T12:00:00Z` and `2026-11-19T17:00:00Z`, equivalent to the intended Nov 19 7:00 AM–noon Eastern window. The response showed the expected technician and AM window. Dispatch Board rendering and the second-trip designation still need verification. The date-range backfill remains pending.

SR `104493` was skipped because its BlueFolder appointment had been removed after cancellation and the SR was closed. Its Dataverse assignment still appeared on the board when observed. Track that as cancellation reconciliation.
