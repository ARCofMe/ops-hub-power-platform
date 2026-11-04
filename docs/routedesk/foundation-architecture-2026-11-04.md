# RouteDesk foundation — architecture v0.1 (2026-11-04)

**Status:** Design baseline, not deployed implementation. This document records agreed product direction and proposed initial slices. Live tenant and repository solution exports remain authoritative for actual implementation.

## Product decision

RouteDesk will become the **primary office operations application**, replacing BlueFolder over time. It is a role-specific office command center for dispatchers, customer service, service managers and administrators. FieldDesk remains technician-facing; PartsDesk remains parts/inventory-facing; a Customer Portal will provide limited external intake and tentative scheduling. All use shared Dataverse/OpsHub data, without duplicating core records.

BlueFolder is a temporary migration/integration dependency. Its current record IDs and statuses should be retained as external mappings, not made the permanent canonical model. Do not switch authoritative writes until data migration, integration and reconciliation are verified.

## Proposed UX navigation

Default **Action Queue**, with task-centric cards and clear next action, owner, age/priority and blocker reason. Additional workspaces: **Dispatch Board** (technician/day/appointment windows), **Service Request Workspace** (customer/equipment/triage/history), **Route Planning** (geographic sequencing/constraints), **Office Close-Out**, **Administration**. Use restrained dark-mode styling and progressive disclosure; avoid dense all-in-one screens.

Roles share one app shell but see permitted tasks/actions. Define Dataverse security roles and row-level access independently of UI visibility. PartsDesk's queue and RouteDesk's queue should use shared task ownership rather than duplicate status logic.

## Lifecycle (proposed canonical workflow)

1. Customer Portal or office creates request; capture customer, site, equipment, complaint, contact preference and source.
2. Intake triage: conditional questions by appliance/subtype, brand/model, complaint and installation/access; flag power/water/error codes as relevant. Office confirms serviceability, warranty/COD, payment/authorization prerequisites.
3. Readiness: assess parts, staffing, access, customer/payment blockers. PartsDesk reports parts readiness; no blockers is prerequisite for release to dispatch, with exceptions/overrides recorded explicitly.
4. Scheduling: customer proposes dates/windows, RouteDesk validates feasibility and confirms appointment; keep appointment commitments separate from proposed route sequence.
5. Dispatch: assign technician(s), confirm skills/staffing, parts readiness and AM/PM/All-Day windows; optimize clusters/backtracking only after hard constraints.
6. FieldDesk executes visit, captures waiver, photos, parts, write-up, signature and outcomes (Completed, Need Parts, NDF, exceptions). Visit completion does not automatically close service request.
7. Exceptions/rework create RouteDesk attention tasks (reschedule, access correction, payment, second tech, parts, follow-up).
8. Office close-out verifies documentation, charges/claim/administrative status, customer communication and final closure.

No forced single linear SR status: distinguish **service-request lifecycle**, **visit outcome**, **appointment status**, **parts readiness**, **payment/authorization**, and **attention tasks**.

## Initial proposed Dataverse domain model (validate against existing tables before adding anything)

Reuse existing Service Requests, Assignments, Technicians, Service Materials, Job Photos, Part Dispositions, Service Waivers and PartsDesk inventory records where available. Evaluate gaps before creating:

- Customer / Service Location / Equipment: identities and contact/address/installation context; reconcile with existing imported BlueFolder customer/equipment data.
- Service Request: stable internal ID, source, customer/site/equipment references, complaint, payer/warranty, lifecycle, external BlueFolder ID.
- Appointment: requested vs confirmed windows, time zone, schedule state, reschedule history; distinguish appointment from Assignment (tech responsibility).
- Assignment: one or more technician relationships for multi-tech visits, sequence/order, field status; existing table may need extension rather than replacement.
- Triage response: question version, appliance/complaint context, answer, source, triage completion.
- Blocker: type, owner, active/resolved, explanation, timestamps; readiness derived from unresolved blockers and verified prerequisites.
- Work Item / Office Task: type, linked SR/appointment, owner team/user, priority, due time, status, next action, event origin and deduplication key.
- Communication Event: channel, direction, recipient, template/context, delivery outcome; no unverified automated SMS/email assumption.
- Audit/integration mapping: immutable source identifiers, timestamps, synchronization result and reconciliation history.

**Design rule:** Don't create all proposed tables at once. Inventory actual solution schema, then implement the smallest vertical slice with test records.

## MVP slice / acceptance

**Slice 1: New Request → Triage → Attention Queue → Ready to Schedule.**
- Intake creates one canonical SR and actionable task.
- Conditional triage captures only relevant appliance/complaint questions.
- Unresolved blockers visibly prevent dispatch readiness.
- Resolving a blocker updates the task/readiness without duplicating SRs.
- Customer scheduling preferences can be recorded but are not confirmed appointments.
- Queue supports owner/role filtering, assignment, task completion, and an audit trail.
- Existing BlueFolder-synced records can be surfaced without creating a second canonical SR.

**Slice 2:** Scheduling board + technician assignment + window validation.
**Slice 3:** FieldDesk outcomes and PartsDesk readiness automatically generate/resolve office tasks.
**Slice 4:** Route sequencing/backtracking warnings, then optimization.
**Slice 5:** Customer Portal request intake and tentative scheduling, office confirmation, notifications.

## Immediate next tasks

1. Inspect current repository solution exports and live Dataverse tables; map actual schema and integration boundaries. Do not infer table names or relationships.
2. Walk through real office intake and scheduling examples; capture handoffs, permissions and exception ownership.
3. Define RouteDesk's queue item schema, state transitions and role permissions; use examples from Need Parts, no answer, access blocked, payment waiting, ready to schedule.
4. Wireframe Action Queue, Request Workspace and Dispatch Board in that order. Review concept before implementation.
5. Build Slice 1 in a development solution with test data and publish/test role-based visibility.
6. Keep roadmap and implementation docs in sync; record test results and gaps.

## Open decisions (do not silently assume)

- Which office roles can create/modify requests, override blockers, schedule, close out or adjust billing?
- Who owns intake triage and what is the minimum viable appliance/complaint question set?
- How to model a two-technician appointment using the existing Assignments table.
- Whether RouteDesk will be a Canvas app, model-driven app with custom pages, or a hybrid. Evaluate against task queue and schedule board UX before committing.
- Customer Portal platform/licensing and identity model (Power Pages candidate, not yet selected).
- Migration boundaries and interim BlueFolder read/write ownership.
