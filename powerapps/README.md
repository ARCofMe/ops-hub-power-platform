# Power Apps Source Snapshots

Power Apps Studio is currently the authoritative runtime editor for the FieldDesk canvas app. Until a repeatable solution/PAC CLI source-export workflow is established, this directory stores reviewed paYAML snapshots of important screens/components so UI structure and formulas are visible in Git history.

## Rules

- Studio remains authoritative for what is actually deployed.
- Snapshots are updated after a screen/component reaches a useful checkpoint, not after every pixel adjustment.
- A snapshot should be copied from Power Apps Studio when possible rather than reconstructed from memory.
- Each snapshot should include a short status header noting whether it is current, partial, or historical.
- Never store connection secrets, API keys, bearer tokens, or environment-specific credentials.
- Architecture/workflow decisions stay under `docs/`; paYAML here records implementation.
- When a proper Power Platform source-control/export workflow is established, these snapshots can be replaced or generated from exported solution source.

## Planned layout

```text
powerapps/
  README.md
  fielddesk/
    screens/
      TodayScreen.pa.yaml
      JobDetailScreen.pa.yaml
      AddNoteScreen.pa.yaml
      JobPhotosScreen.pa.yaml
      CapturePhotoScreen.pa.yaml
      PartsScreen.pa.yaml
      DOAScreen.pa.yaml
    components/
```

## Current FieldDesk checkpoint

Job Detail V2 is being rebuilt around three zones:

1. fixed/protected Overview with customer, address, contact actions, appliance/model/serial, complaint, and appointment window;
2. flexible Work area with notes/history plus Add Note and Photos actions;
3. fixed bottom actions for Parts and a future guided Continue / Finish Job workflow.

RouteDesk remains authoritative for route order. FieldDesk is the technician execution surface.

The current Job Detail paYAML should be captured from Studio at the next implementation checkpoint before further structural changes.
