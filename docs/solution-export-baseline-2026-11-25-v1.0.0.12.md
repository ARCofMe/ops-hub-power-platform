# ARCOM OPS HUB 1.0.0.12 — solution export delta and dispatch-review audit

**Inspection basis:** Direct read of user-uploaded unmanaged solution exports `ARCOMOPSHUB_1_0_0_11.zip` and `ARCOMOPSHUB_1_0_0_12.zip`, including both package manifests and all packaged file hashes, plus source inspection of the one added flow. **This is an offline ZIP comparison**, not a tenant run, publish, import test, or inspection of Dataverse record data. Read alongside [v1.0.0.11 baseline](solution-export-baseline-2026-11-25.md) and [dispatch/admin reconciliation](routedesk/dispatch-admin-reconciliation-2026-11-20.md).

## Exact 1.0.0.11 -> 1.0.0.12 delta

| Area | Before | After | Finding |
|---|---:|---:|---|
| Cloud-flow JSON definitions | 12 | 13 | **One added**: `Workflows/RD-AUTO-TomorrowsDispatchReview-CFB66AE3-75E8-F111-84E9-70A8A5AF3252.json` |
| Dataverse table definitions | 34 | 34 | Unchanged |
| Canvas apps | 2 | 2 | RouteDesk and FieldDesk inner `.msapp` contents **byte-for-byte unchanged** |
| Model-driven apps | 2 | 2 | No corresponding package-file change |
| BlueFolder connector and connection references | 1 connector / 4 references | Same | Files and references unchanged |
| Missing-dependency entries | 7 | 7 | Still present; clean import not verified |
| Existing flow definitions | 12 | 12 | All existing workflow JSON files byte-for-byte unchanged |

Only three top-level ZIP entries changed: `solution.xml` (version and new root component), `customizations.xml` (new Workflow metadata), and the **new** workflow JSON. No table or Canvas source changes occurred.

New exported workflow name is **`RD-AUTO-Tomorrow's Dispatch Review`** (hyphen rather than the typographic dash used in some session notes). Exported Workflow metadata has `StateCode=1`, `StatusCode=2` (active in package); this does not prove it is currently executing on a schedule.

## What the new flow actually does

The exported trigger is **manual**: Request/Button with no inputs; **no recurrence trigger**. It initializes a target date using `addDays(utcNow(), 1, 'yyyy-MM-dd')`, then:

1. Lists Dataverse Assignments with Eastern-local start-of-day/end-of-day converted to UTC in an `arcom_appointmentstart` interval filter, ordered by start.
2. Counts assignments, lists up to **100 Technicians**, and lists saved `cr746_technicianroutedaies` for the target date. That plural entity-set spelling is explicitly present in the exported Dataverse schema and is not a typo invented by the flow.
3. For each Assignment, retrieves the linked Service Request, flags missing `arcom_serviceaddress`, checks the `cr746_readinessblockers` table for numeric statuses 151650000/151650001, verifies technician identity and checks start/end Route Place lookups.
4. Route-anchor precedence: if a `Technician Route Day` record exists for the technician/date, check its start/end values; otherwise check the Technician's default start/end. It deduplicates blocker and route-anchor exception strings.
5. Appends an empty-schedule warning when the assignment query returns none; composes either an exception summary or an all-clear summary. Both summary strings retain an explicit historical-import timestamp warning.
6. Terminates with `DISPATCH_REVIEW_INCOMPLETE` if the final decision action fails/skips/times out.

This is an **exception-review/reporting** flow, not a central readiness enforcement service and not an automatic appointment publisher.

## Important issues found in source

### P0 — UTC 'tomorrow' differs from Eastern-local tomorrow in the evening

`varTargetDate` currently evaluates `addDays(utcNow(), 1, 'yyyy-MM-dd')`. Once the UTC calendar has rolled into the following day (roughly **7 PM Eastern in winter / 8 PM in summer**), this gives the **day after tomorrow** in Eastern local terms. The downstream assignment filter correctly converts Eastern midnight boundaries, but it can be targeting the wrong calendar date.

**Proposed minimal fix in SET - Target Date:**

```text
addDays(
    convertTimeZone(utcNow(), 'UTC', 'Eastern Standard Time'),
    1,
    'yyyy-MM-dd'
)
```

Do not claim this change is applied; exported flow still contains the old formula. Regression test both before and after the UTC day rollover, including daylight saving dates.

### P1 — not scheduled or delivered automatically

Despite `RD-AUTO` naming, it is a **manual Button** flow. There is no Recurrence trigger, Teams post, Outlook send, or other delivery action in the exported definition. Output is shown in Compose run history only. If the intended behavior is every evening/morning, schedule **after** fixing local-date selection, and deliver the summary to an approved dispatch channel.

### P1 — bounded list reads

`DV - List Technicians` explicitly uses `$top:100`; the Assignment and Route Day List rows have no export-visible configured pagination/continuation. In larger data sets this could silently omit records and produce false warnings or misleading `All Clear`. Verify pagination and effective counts before operational reliance.

### P1 — limited readiness scope

Current exceptions cover missing service address, unresolved explicit blockers, missing technician record, and missing start/end route places. The flow **does not check** all required warranty/payment verification, physical parts custody, hard skills/brand/SBB or ZIP locks, technician overlapping bookings, or route feasibility. `ALL CLEAR` means only **no exceptions among the checks implemented**, not that appointments are dispatch-safe. It does not block RouteDesk direct Canvas Publish.

### P2 — error and data hygiene

- A missing/invalid Service Request lookup can fail `Get item` and interrupt the review; a useful dedicated broken-SR exception path has not been shown.
- The `151650000` / `151650001` blocker status values need interpretation against current choice metadata and a test of each state. The exported code establishes the comparison, not its business correctness.
- Historical BlueFolder appointment timestamps were previously shifted by an import-as-UTC error. Existing rows have **not been proven fully backfilled**; the report explicitly warns about it.
- Avoid duplicate writes and preserve RouteDesk native state when future real BF sync parents are connected.

## Dispatch requirements implication

The earlier **“dispatch review flow absent from solution export” gap is now closed** for package/source control. The new export **does not** change the live RouteDesk app, fix the missing wiring to Route Place / Technician Route Day tables, centralize authoritative readiness, implement conflict-safe publish, or add scheduling automation.

## Next small development checkpoint

1. **Fix the target-date expression** using Eastern-local `convertTimeZone`, then manually test before/after UTC midnight and verify the query date.
2. Decide whether to make this truly scheduled and where to send the summary; do not imply it already notifies dispatchers.
3. Validate results on a known technician/day and inspect pagination for assignments and Route Day rows.
4. Continue the separate priorities in the 1.0.0.11 baseline: verify Canvas queue filters; wire daily route anchor UI; build shared readiness and safe publish; then connect real BlueFolder source to the assignment child.
5. Preserve a fresh unmanaged export after changes, keep raw ZIPs out of GitHub, and rerun the source-based delta analysis.

**No production changes performed by this review.**
