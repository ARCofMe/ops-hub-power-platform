# Contact screen visual refresh — November 10, 2026

Four proposed screen replacements derived from user-supplied current Studio YAML. Two uploaded LocationContactsScreen files were byte-identical; one version is retained. Original input snapshots are in before/.

## Apply
Open the individual .pa.yaml file in GitHub, use Raw, copy all, and replace the matching screen through Studio View code using the previously working import procedure. Replace existing screens, do not create duplicates with the same control names. Save a Studio backup first. Import one screen at a time and Preview.

- [ContactEditScreen](ContactEditScreen.pa.yaml)
- [RequestContactEditScreen](RequestContactEditScreen.pa.yaml)
- [LocationContactEditScreen](LocationContactEditScreen.pa.yaml)
- [LocationContactsScreen](LocationContactsScreen.pa.yaml)

## Changes
Consistent 72px themed screen headers; centered form width capped at 1080px; two-column card arrangement; labels and classic input theme colors; consistent footer Save/Cancel. Location history uses a centered full-height list and its existing Current/All History query. Date/time controls and their metadata are retained; no date column behavior change.

Manual screen coordinates replace problematic outer auto-layout wrappers. Existing wrappers are retained as hidden empty named controls. Form/card/control names and binding formulas remain intact.

## Two deliberate behavior corrections
ContactEditScreen input had Cancel executing the same LastSubmit/refresh/success-notification block as form OnSuccess. Cancel now ResetForm, clears varCreatingContactForRequest and Back.
Its Save button previously cleared varCreatingContactForRequest before SubmitForm; it now only submits, leaving existing OnSuccess to clear that flag after a successful save. This preserves the intended new-person feedback.

The request form's existing hidden New Contact button remains hidden; visibility is not changed as part of this restyle.

## Checks and limits
All four YAML files reparse; original controls retained (37 / 35 / 40 / 8). Static comparisons preserve 171 action/data/visibility properties except the two deliberate OnSelect fixes; screen lifecycle properties unchanged. This is not Power Apps compilation or runtime verification. Modern inputs retain native styling where control-specific theme properties were not established.

## Studio acceptance
1. Contact edit loads correct person, Save persists, Cancel discards; new-person flow returns to request roles with correct message.
2. Request-link form prefill, multi-select roles, existing/new modes, duplicate rejection, Save/Cancel.
3. Location relationship clears both dates, save/reopen blank, rejects end-before-start, Cancel discards.
4. Current/All History remains restricted to selected location and Edit Location Roles opens correct row.
5. Inspect at desktop widths and both light/dark themes; check date time selectors and multiline instructions fit; do not publish based on parsing alone.

Not a fresh solution export or deployed app. User confirmation pending.
