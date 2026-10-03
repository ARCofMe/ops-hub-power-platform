# Development Setup

## Phase 0 — Microsoft prerequisites

Before source export exists, create/use a Power Apps Developer environment with Dataverse.

Create one unmanaged solution:

- Display name: `ARCoM Ops Hub`
- Suggested unique name: `ARCoMOpsHub`
- Publisher: create an ARCoM publisher rather than using the default publisher.
- Suggested publisher prefix: `arcom`

Do not create production connections or store BlueFolder credentials in the repository.

## Phase 1 — thin vertical slice

Build only enough to prove:

1. BlueFolder authentication/integration.
2. Read a technician/user identity mapping.
3. Read assignments/service requests for a bounded date window.
4. Normalize/map the required fields.
5. Upsert them into Dataverse.
6. Show Today's jobs in a minimal FieldDesk Canvas app.
7. Open a minimal Job Detail view.

Do not build RouteDesk, PartsDesk, routing polish, dashboards, or closeout until this path works.

## Source control

Power Apps is edited primarily in Power Platform, but the solution should be exported/unpacked into `solutions/` using supported Microsoft Power Platform tooling (PAC CLI / solution source control workflow).

The repository should contain source artifacts and documentation, not credentials or environment-specific secrets.

## Verification gate for Milestone 1

A milestone passes when:

- a known BlueFolder technician can be mapped to a Microsoft user
- a bounded set of real/test BlueFolder assignments reaches Dataverse
- rerunning sync updates rather than duplicates records
- FieldDesk Today displays the expected jobs
- Job Detail opens the correct SR
- BlueFolder IDs remain traceable
- an integration failure produces an actionable error rather than silently dropping data
