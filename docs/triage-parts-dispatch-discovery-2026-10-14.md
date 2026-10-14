# Discovery decisions — triage and parts-to-dispatch handoff (2026-10-14)

Source: spoken workflow discovery on 2026-10-14. These are **business requirements and proposed design directions**, not implemented or tested software. Preserve existing BlueFolder status values; names below are business-language descriptions unless verified against the company's status configuration.

## Confirmed operating practice / product boundaries

- **Primary objective of pre-visit triage: first-time fix.** Gather enough appliance-, brand-, configuration-, and complaint-specific information to dispatch the right technician, equipment and likely parts before the first visit whenever possible.
- **RouteDesk owns intake and pre-visit triage** (or exposes the triage function through a shared office/admin surface). This is not a PartsDesk responsibility. Triage often happens before the technician goes on site and may occur before scheduling.
- **PartsDesk owns parts operations and readiness handoff.** Once incoming parts have been received and reconciled, parts staff update the service-request workflow so dispatch knows it can be scheduled **if no other blocking prerequisite exists**. The preferred handoff is **Ready to Schedule**; PartsDesk does not choose appointment dates or dispatch technicians.
- **RouteDesk/dispatch owns the appointment decision.** Jobs with no required parts, including initial diagnosis/triage visits, may proceed directly to scheduling. A job may also have been scheduled ahead of parts arrival based on ETA; that case needs deliberate handling rather than erasing the existing appointment.
- **FieldDesk owns technician visit outcomes and facts.** Relevant technician outputs include Need Parts, Completed, and Reschedule/field exception. FieldDesk should not be an interface for purchasing, receiving, tracking, or unrelated service-request status administration.
- **Blocking conditions remain significant.** Existing operational statuses include Waiting on Customer (a broad category such as pending approval) and a distinct Waiting for Payment. In-transit orders may use a status such as Check Tracking; the exact tenant-specific status text/code must be verified. Receipt of every part must **not** blindly override a customer, payment, access, or staffing blocker.
- **Current manual behavior:** if parts arrive but customer authorization is still needed, someone must explicitly move the service request to the correct waiting state. Potential automation is a design opportunity, not a confirmed workflow.

## Proposed architecture and rules (not yet approved/implemented)

1. Treat parts readiness as a **separate fact** from the service request's overall workflow status and from appointment scheduling. For example: all required parts received = true; customer approval = pending; overall status = Waiting on Customer. The readiness event should not destroy the blocking state.
2. PartsDesk signals **Parts Ready** and offers or triggers a rules-based transition to Ready to Schedule only when no other blocker remains. Require office review for ambiguous statuses and prebooked appointments.
3. RouteDesk triage should use **conditional question sets** indexed by appliance type/subtype, brand/model where known, complaint category, and installation/access conditions. Do not force a single long universal questionnaire.
4. Capture actionable prep outcomes, such as **stacked laundry = potential second person/access planning** or **wall oven in corner = different dolly**. The triage result should be visible to scheduling, parts planning and the technician.
5. Keep the underlying status transitions and event history in shared Dataverse/Ops Hub workflow state, with BlueFolder mapping/coexistence rules until validated write-back is available. This is not an app-owned shadow service request.

## Appliance/complaint-specific triage examples from field experience

- **Stacked washer/dryer?** A major must-ask when the appliance/configuration makes access or lifting relevant. A stacked installation can change crew/equipment readiness and may prevent work if unprepared.
- **Wall oven installation:** Mounted along a flat wall versus in a corner affects which dolly/service equipment the technician needs.
- **Laundry subtype:** Top-load washer and front-load washer should not automatically receive the same diagnostic questions.
- **Symptom-driven questions:** Does the appliance have power? For relevant water-using machines, is water available? Are lights blinking or error indicators showing, and precisely which ones? Error indications can steer the initial diagnosis and preselected parts.
- **Location:** Residential versus commercial can change service logistics/requirements.

These are examples, **not** a universal mandatory field list. Required/optional depends on the equipment, symptom and service context.

## Candidate triage data model (design suggestion only)

- Service Request ID / equipment reference; appliance type and subtype; brand, model and serial if known; normalized complaint category plus customer free-text description.
- A versioned **Triage Question Definition** (question, supported appliance subtype/brand/complaint filters, input type, required-when condition, intended impact).
- **Triage Answer** rows associated with the request, with answer/unknown/not-applicable distinction, source (customer/office/technician), recorded by/date and revisions.
- Derived **Service Prep Requirements** (helper, appliance-moving equipment, service access, possible advance parts), each with ownership, priority and verification state.
- Separate **Parts Readiness** and **Scheduling Blockers** (approvals, payments, access, personnel), plus status transition audit events.

Do not implement new tables until the existing Dataverse schema and BlueFolder mapping are reconciled.

## Test scenarios for later acceptance

1. Initial visit needs no parts: RouteDesk can schedule an initial diagnostic call; FieldDesk later records visit outcome.
2. Technician requests two replacement parts: PartsDesk receives the request, orders/receives both; RouteDesk is alerted when genuinely ready for a return appointment.
3. One of two parts still missing: no Ready to Schedule.
4. All parts received but approval/payment pending: preserve the blocker; do not auto-schedule.
5. Follow-up appointment prebooked before parts arrive: receipt changes parts readiness without clobbering the appointment.
6. Stacked laundry / corner wall oven: triage captures special handling, and the tech and dispatcher see it in advance.

## Open decisions / discovery

- Which role enters triage answers, and when (customer portal, call taker, dispatcher, triage specialist)?
- Which *exact* BlueFolder status values and IDs are configured (Ready to Schedule, Scheduled, Waiting on Customer, Waiting for Payment, Check Tracking)? Which entity/role may write each during migration?
- What happens to existing scheduled appointments if ETA slips, and who decides whether all required parts are truly ready?
- What other blockers prevent release to dispatch, and what is the authoritative precedence/transition policy?
- For an initial service request, when may office triage order likely parts before the first technician diagnosis, and how are unused parts reconciled?
- Establish complaint-based question sets incrementally, beginning with one appliance/symptom pair and real examples rather than a generic must-have/nice-to-have survey.

Related references: [Architecture](../architecture.md), [Workflow](../workflow.md), [Roadmap](../roadmap.md), [BlueFolder mapping](../bluefolder-mapping.md).
