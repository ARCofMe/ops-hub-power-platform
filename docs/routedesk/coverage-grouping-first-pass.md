# Coverage grouping — first pass

## Evidence and status
User and assistant reviewed zone/location screenshots and grouped imported zones through the working territory/zone editor. User reported the last zone saved. This records the proposed groupings used in the walkthrough, not an exported Dataverse inventory. Only some completed assignments were shown; verify current records before automated changes. Imported — Territory Review has not been independently shown empty.

All boundaries are provisional and based on currently displayed imported locations, not contractual boundaries, verified geofences or a complete customer inventory. Preferred days were instructed left unchanged. Zone names and matching keys preserved; zone codes populated separately.

## Territory / zone map

| Territory | Proposed code | Zones |
|---|---|---|
| Midcoast & Greater Bangor | ME-MID-BGR | O - ME NORTH EAST(2); P - ME CENTRAL EAST(2); T - ME Central East |
| Central & Western Maine | ME-CENT-WEST | S - ME CENTRAL WEST; Q - ME WEST; V - CENTRAL |
| Greater Portland & Casco Bay | ME-GTR-PTLD | R - ME SOUTH(N); W - ME South |
| York County & Southern Maine | ME-YORK-SOUTH | W - ME SOUTH(S) |
| White Mountains & Mount Washington Valley | NH-WHITE-MTN | STT-12NH(South); U - ME/NH WEST |
| Seacoast Maine & New Hampshire | ME-NH-SEACOAST | X - ME/NH South |
| Southern New Hampshire & Merrimack Valley | NH-SOUTH-MV | Y - NH SOUTH |
| New Hampshire Lakes Region & Plymouth | NH-LAKES-PLY | Z - NH WEST |
| North Texas — Samsung SBB | TX-SBB-NORTH | S21-NORTH; S21-SOUTH |
| Central New Hampshire — Samsung SBB | NH-SBB-CENTRAL | S41-NORTHEAST |
| Southern New Hampshire — Samsung SBB | NH-SBB-SOUTH | S41-SOUTHEAST |
| Central Maine — Samsung SBB | ME-SBB-CENTRAL | S54-CENTRAL |
| Greater Bangor — Samsung SBB | ME-SBB-BANGOR | S54-EAST |
| Western Maine — Samsung SBB | ME-SBB-WEST | S54-WEST |

The screenshot of O confirms moved under Midcoast & Greater Bangor with linked locations retained. Remaining saves largely user-reported through sequential walkthrough.

## Preserve meaning
User explicitly confirmed S21 and S41 are Samsung SBB territory signifiers and labeled S54 as SBB. STT meaning is unknown; preserve STT-12NH(South) verbatim and document uncertainty.
Samsung program affiliation and geographic coverage currently coexist in territory labels. Future model should represent program/contract coverage separately without duplicating physical locations. Geographic overlap does not imply duplicate records or exclusive boundaries.
Location moves were not requested: reparent whole zones, preserving their existing location links. Keep zone match keys stable so recurring imports reuse native zones rather than resetting territory assignments.
Keep staging territory IMPORT-REVIEW for newly discovered zones; do not delete or rename its code, since resolver flow references it.

## Location data review backlog
Screenshots showed: town-only addresses; repeated 52 Long Street Brunswick entries; an email address in a town position; Portland paired with postal code 04551; map-verification text and access directions embedded in address strings; apparent other duplicates; Center Barnstead as an inland outlier in X; multiline address clipping in tree rows. These are review candidates, not proven duplicate identities or corrected geography.
Do not auto-merge/delete/reassign based on screenshot similarity. Compare source location IDs, unit identifiers and related requests first. No personal email/address payload is copied here beyond the repeated-address review reference.
Tree uses nondelegable branch collection loading and may omit rows above app limits; imported inventory completeness remains unverified.

## Next UI work
- Confirm staging territory has no current reviewed zones remaining, without removing it.
- Fix tree multiline location rows (title height/metadata placement).
- Add useful search and expand/collapse tools, then technician-zone coverage design if user chooses.
- Actual preferred service days and technician assignments need user confirmation; do not infer from territory labels.
- TEST – Territory Editor remains a test record pending deliberate cleanup; do not remove if it has relationships.
- Capture fresh planner and edit screen code after manual fixes; reconstructed repository proposals are not full tenant exports.

## Flow work remains paused
Parent/child location resolver integration has been configured but full end-to-end coverage remains pending. Latest screenshot before design work showed existing SR update success and link condition false/skipped; reason requires refreshed count/lookup inspection. No claim all missing locations are now auto-imported or every SR is linked.
