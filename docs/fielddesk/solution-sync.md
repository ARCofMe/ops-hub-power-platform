# FieldDesk Power Platform solution synchronization

## Goal
Make the current Power Apps Studio implementation reproducible in GitHub, without overwriting working formulas with older repository snapshots.

## Checkpoint procedure
1. Save and publish the Canvas app in the correct development environment. Record environment and solution names, app version, export timestamp and tester (avoid secrets).
2. Export the **unmanaged** development solution from Power Apps > Solutions; include required components. Keep the downloaded ZIP as a local backup. Do not use a managed export as editable source.
3. Using the installed, version-appropriate Power Platform CLI, unpack the solution into a clean working directory, e.g. `pac solution unpack --zipfile <export.zip> --folder <working-folder> --packagetype Unmanaged`. Verify exact CLI flags with `pac solution unpack --help` in that environment.
4. Compare the unpacked source against `solutions/ARCOMOPSHUB/`. Review Canvas app source, Dataverse metadata, flows, connectors, connection references and environment variables. Do not blindly overwrite with historical `powerapps/fielddesk/screens/` snapshots.
5. Ensure no tokens, passwords, private customer data or production connection values are included. Retain connection-reference *definitions* where required, not secrets.
6. Review diffs for expected features: Visit start/end, Part Requests and Lines, DOA replacement line, trip/history display and cancellation restrictions.
7. Validate the unpacked source can be repacked and imported into a **test** environment; run the verification matrix. Do not assume a successful unpack means deployability.
8. Commit the validated source and documentation together. Record export version, test outcomes, limitations and commit SHA.

## Current state
Repository source snapshots predate some tested Studio changes. No fresh tenant export was supplied in this checkpoint; no assertion of parity or deployability is made.
