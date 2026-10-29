# FieldDesk checkpoint — Job Exceptions and Service History (2026-10-29)

## Implemented and manually verified in Power Apps Studio (not source-controlled deployment)
- Dataverse **Job Exceptions** new Choice columns:
  - **Exception Status**: Awaiting Office, Waiting on Customer, Resolved, Cancelled; default Awaiting Office.
  - **Office Decision**: optional/blank until decision; Stay On Site, Leave Site, Proceed With Service.
- JobExceptionScreen Save button Patch now sets `'Exception Status': 'Exception Status (Job Exceptions)'.'Awaiting Office'`. Existing exception reason, notes, Office Notified, Occurred At, Assignment, Service Request, error handling and Back() retained.
- Dataverse test record for Service Request #103656 showed Awaiting Office and blank Office Decision.
- ServiceHistoryScreen `lblExceptionHistoryMeta.Text` now appends `Text(ThisItem.'Exception Status')` after date and office-notified indicator. Screenshot verified.
- Service History technician notes empty state: `lblSHNoNotes` inside `conSHNotes` shows "No current notes found." when matching note filter is empty. Notes gallery `galSHNotes` template size 108; height capped at 465. Parent `conSHNotes` has FillPortions=0 and dynamic height capped at 575. ALL and CURRENT assignment tabs were manually tested, including two notes, correct newest-first display, empty state, and Job Exceptions remaining accessible.

## Verified gallery source
```powerfx
SortByColumns(
    Filter(
        'Technician Notes',
        'Service Request'.'Service Request' = varSelectedServiceRequest.'Service Request' &&
        (IsBlank(varHistoryAssignmentId) || Assignment.Assignment = varHistoryAssignmentId)
    ),
    "createdon",
    SortOrder.Descending
)
```

## Dynamic sizing formulas used
`conSHNotes.Height`:
```powerfx
With(
    {
        noteCount: CountRows(
            Filter(
                'Technician Notes',
                'Service Request'.'Service Request' =
                    varSelectedServiceRequest.'Service Request' &&
                (
                    IsBlank(varHistoryAssignmentId) ||
                    Assignment.Assignment = varHistoryAssignmentId
                )
            )
        )
    },
    If(noteCount = 0, 110, Min(110 + noteCount * 108, 575))
)
```

`lblSHNoNotes.Visible`:
```powerfx
IsEmpty(
    Filter(
        'Technician Notes',
        'Service Request'.'Service Request' =
            varSelectedServiceRequest.'Service Request' &&
        (IsBlank(varHistoryAssignmentId) || Assignment.Assignment = varHistoryAssignmentId)
    )
)
```

`galSHNotes.Height`:
```powerfx
Min(
    CountRows(
        Filter(
            'Technician Notes',
            'Service Request'.'Service Request' =
                varSelectedServiceRequest.'Service Request' &&
            (IsBlank(varHistoryAssignmentId) || Assignment.Assignment = varHistoryAssignmentId)
        )
    ) * 108,
    465
)
```

## Important caveats / future work
- These are **notes about changes made in Power Apps Studio**, not a deployment or export of the Canvas app. Do not claim repo code applies these changes.
- Verify gallery `Visible` is not using invalid `galSHNotes.Items` property reference (Studio reported it invalid); during debugging it was reset to `true`. Avoid circular visibility/AllItems references.
- CountRows(Filter(...)) may have Dataverse delegation limitations for larger datasets; use a scalable count strategy if necessary.
- "Office Notified" is a technician-reported checkbox, **not** verified office acknowledgment.
- RouteDesk should eventually own office decision, 15-minute wait/clearance, and notifications. No RouteDesk, PartsDesk, Teams automation or flows were built in this session.
- Keep no-show exceptions separate from completed visits/trip counting; don't automatically authorize departure at timer expiration.
- Next FieldDesk review: job start, Need Parts, repair completion, exception handling and active-visit safeguards; test note galleries with more than four notes and different assignments.
