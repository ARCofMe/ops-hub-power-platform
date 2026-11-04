# FieldDesk waiver screen — implementation checkpoint (2026-11-03)

**Source of truth:** Live Power Apps/Dataverse and the next solution export. This is a conversation-reported implementation checkpoint, **not** a checked-in Canvas app or verified tenant export. Do not assume formulas below were independently runtime-tested.

## Screen and UI changes reported saved

- `WaiverScreen` uses dark background `RGBA(17,24,39,1)`; main waiver body changed to charcoal `RGBA(31,41,55,1)`; agreement and labels lightened. Existing classic text inputs were kept; the user reports limitations changing input colors. Signature pad remains light for legibility.
- `txtWaiverSigner.Default` uses `Coalesce(varCurrentWaiver.'Signer Name', varSelectedServiceRequest.'Customer Name', "")`. Screenshot shows prefill working on a test SR; name stays editable for another authorized signer.
- Increased signer label height/min-height to 40 to fix clipping.
- Preview screenshots show scrollable waiver body and fixed bottom buttons on desktop and mobile. Exception reason field is accessible by scrolling.
- Added `lblWaiverMovementWarning` in waiver body, visible for Declined/Deferred.
- Added `lblJobWaiverStatus` on `JobDetailScreen`: Signed shows movement authorized; Declined/Deferred/Pending/missing show DO NOT MOVE.
- `JobDetailScreen.OnVisible` reportedly appended `Set(varCurrentWaiver, If(IsBlank(varSelectedAssignment), Blank(), LookUp('Service Waivers', Assignment.Assignment = varSelectedAssignment.Assignment)))` to avoid stale status when switching jobs.

## Confirmed Dataverse choice values

Service Waivers > Waiver Status:
- Pending = 886400000
- Deferred = 886400001
- Signed = 886400002
- Declined = 886400003

## Operational rule clarified

**Declined waiver prohibits technician movement of the appliance.** Frequently this prevents repair completion, but service that does not require movement may still be possible. Deferred/unavailable/pending is not authorization to move. A refusal is distinct from the visit outcome and must not automatically close the SR. The roadmap's existing statement that the waiver is *not a hard workflow gate* refers to allowing the technician to continue/document an exception, **not** permission to move an appliance without authorization. Commercial visit exemptions remain a separate roadmap requirement; not verified implemented here.

## Button and field protection changes reported saved

- `btnWaiverDecline.OnSelect` changed from placeholder notification to Dataverse `Patch('Service Waivers', ...)` creating/updating record, setting Declined, reason, presented/exception timestamps, then warning and navigating to JobDetailScreen on success.
- `btnWaiverSave`, `btnWaiverDefer`, `btnWaiverDecline`: DisplayMode disabled for Signed/Declined; corresponding OnSelect guards configured to avoid changing finalized status.
- `txtWaiverSigner`, `penWaiverSignature`, `txtWaiverException`: DisplayMode.View for Signed/Declined.
- `btnWaiverClear`: disabled for Signed/Declined.
- These are **client-side guards**, not server-enforced authorization or concurrency protection.

## Current blocker — resume here

**Step 22 runtime test:** On WaiverScreen, Sign & Save with a drawn signature displays `No waiver record found. Save the waiver first.` Screenshot confirms this warning. Existing `btnWaiverSave.OnSelect` stops on `IsBlank(varCurrentWaiver)` before invoking `FieldDesk_SaveWaiverSignature.Run(...)`. A new waiver must be created **before** the signature flow is invoked. User paused before Step 23.

**Next action (Step 23):** Inspect `WaiverScreen.OnVisible` and current `btnWaiverSave.OnSelect`; preserve signed/declined guards. Refactor Sign & Save to create a Pending waiver if missing, then upload signature to that record, then set Signed only on confirmed upload success. Handle partial failures/retries without duplicate waivers or orphaned signatures; preserve existing waiver text/version and audit fields. Test on a dedicated test assignment.

## Additional issues to verify before release

1. `btnWaiverDecline` reason fallback uses `Coalesce(Trim(txtWaiverException.Text), "Customer declined movement waiver.")`. In Power Fx, empty string handling should be checked; prefer an explicit `IsBlank(Trim(...))` guard if fallback doesn't populate. Test Declined persistence and read-only state.
2. Warning currently appears only for Declined/Deferred on WaiverScreen; **Pending/missing** is also unauthorized. JobDetailScreen label covers it, but verify both surfaces are consistent.
3. `varCurrentWaiver` is assignment-scoped by lookup; validate lookup cardinality and switching assignments. Avoid stale cached status if another user changes the record.
4. Confirm that signature bytes are actually uploaded and associated with the correct waiver, and that signed waiver record cannot be overwritten via alternate paths.
5. Implement **workflow-level** restriction/acknowledgment (not just labels), while allowing no-movement service or an exception outcome. Distinguish movement authorization from job completion.
6. `btnWaiverDecline` should not overwrite a previously signed or declined record; re-check persisted record and server permissions. Existing UI guards alone are not a security boundary.
7. Commercial exemptions, exact waiver version, signed timestamp, assignment/SR association, and separate end-of-visit signature need acceptance testing.
8. Export/unpack current Power Platform solution and compare to repository. No live YAML/formula source was committed in this checkpoint.

## Existing YAML snapshot provided in conversation

`WaiverScreen.OnVisible` originally:
```powerfx
Set(varCurrentWaiver, LookUp('Service Waivers', Assignment.Assignment = varSelectedAssignment.Assignment))
```

Original `btnWaiverSave.OnSelect` checks selected job, then `IsBlank(varCurrentWaiver)` and displays `No waiver record found. Save the waiver first.` Only after this check does it call `FieldDesk_SaveWaiverSignature.Run(Text(varCurrentWaiver.'Service Waivers'), {file:{name:"WaiverSignature.png",contentBytes:penWaiverSignature.Image}})` and Patch Signed. That explains the observed failure without requiring a speculative connector diagnosis.
