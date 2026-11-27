# Dispatch Queue active blocker gallery

On November 26, 2026, the user confirmed the corrected `galDQActiveBlockers.Items` formula worked in RouteDesk Studio. The gallery lists Open and In Progress blockers for the request selected in `galServiceRequests`. It sits in the request overview. The triage panel handles editing and resolving blockers.

## Verified Items formula

```powerfx
With(
    {selectedSRNumber: galServiceRequests.Selected.'Service Request Number'},
    If(
        IsBlank(selectedSRNumber),
        Blank(),
        Filter(
            'Readiness Blockers' As blocker,
            blocker.'Service Request'.'Service Request Number' = selectedSRNumber &&
            (
                blocker.'Blocker Status' = 'Blocker Status (Readiness Blockers)'.Open ||
                blocker.'Blocker Status' = 'Blocker Status (Readiness Blockers)'.'In Progress'
            )
        )
    )
)
```

Studio rejected the earlier record-to-record equality. The working formula compares the request numbers and evaluates the blank-selection guard before querying Dataverse.

Capture the gallery layout and child controls in the next Studio export and reconcile [DispatchQueueScreen.pa.yaml](ui/navigation/DispatchQueueScreen.pa.yaml).
