# FieldDesk — assignment-based trip numbering (verified 2026-10-28)

## Decision

A **Service Request** is the repair ticket; an **Assignment** is a scheduled technician appointment; a **Visit** is the Dataverse record of work actually performed. The TodayScreen **TRIP N** badge should be based on chronological **Assignments for the same Service Request**, not on the count of Visits or linked Service Requests.

BlueFolder may clone Service Requests for billing/return-work reasons. The optional `linkedToServiceRequestId` relationship is a separate concern and is **not required** for counting trips within a single Service Request.

## Verified example

BlueFolder Service Request **102934** had four assignments, all visible in the BlueFolder ticket:

| Appointment date | Expected badge |
| --- | --- |
| 2026-10-08 | TRIP 1 |
| 2026-10-15 | TRIP 2 |
| 2026-10-16 | TRIP 3 |
| 2026-11-06 | TRIP 4 |

Initially only October 8 and November 6 were visible in Dataverse; historical dates were imported separately. After all four were visible, FieldDesk's November 6 TodayScreen badge rendered **TRIP 4**. Another visible first appointment rendered **TRIP 1**. The editor showed no delegation warning for the working formula, although production-scale delegation behavior has not been proven.

## Working Canvas app formula

Control: `TodayScreen > galTodayJobsFlex_1 > conAssignmentBadges > lblTripNumber`

Property: `Text`

```powerfx
With(
    {
        srNumber: ThisItem.'Service Request'.'Service Request Number',
        currentStart: ThisItem.'Appointment Start'
    },
    "TRIP " &
    Text(
        CountRows(
            Filter(
                Assignments,
                'Service Request'.'Service Request Number' = srNumber &&
                'Appointment Start' <= currentStart
            )
        )
    )
)
```

Set `lblTripNumber.Visible` to `true` to display the badge.

An earlier formula captured the whole lookup record (`currentSR: ThisItem.'Service Request'`) and compared to `currentSR.'Service Request Number'` inside the Dataverse filter; it produced a network error: **“The right side of the 'Equal' operator must be a constant value.”** Capturing the scalar `srNumber` in `With` resolved the observed error.

## Follow-up / not yet verified

- Decide whether canceled, deleted, or rescheduled Assignments should count as trips; the current formula counts every imported Assignment dated on or before the current one.
- Define a deterministic tie-breaker for multiple Assignments with the same `Appointment Start`.
- Verify behavior at production Dataverse volume, especially delegation and CountRows limits; absence of an editor warning is not a full scalability test.
- Confirm all historical Assignments are imported; missing appointments make trip numbers inaccurate.
- Decide how to present trip numbering across **different but linked** BlueFolder Service Requests; do not conflate that with the confirmed same-ticket assignment count.
- The Power Automate Service Request linking work was configured separately; this document does **not** claim its Dataverse lookup writes were successfully tested.
- Canvas app changes were made in the Power Apps editor. This repository note documents the verified formula; it is **not** an exported/unpacked solution update.
