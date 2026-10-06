# Architecture

## North star

ARCoM Ops Hub is being built as a self-sustaining field service management platform for the company, not as a permanent BlueFolder companion.

The target system owns the complete service lifecycle:

```text
Customer / Website
        |
        v
Availability + Scheduling
        |
        v
Dataverse operational core
   |        |        |
   v        v        v
RouteDesk FieldDesk PartsDesk
   \        |        /
    \       |       /
     Inventory / Parts
        |
        v
Billing, follow-up, reporting, automation
```

BlueFolder is a migration source and temporary upstream system while ARCoM capabilities are proven. New design decisions must not assume BlueFolder will always exist.

## System ownership during migration

### BlueFolder currently owns

Customers, customer locations, equipment, service requests, assignments/appointments, native SR status, BlueFolder comments, labor, materials, attachments, and BlueFolder users.

### Dataverse currently owns

ARCoM workflow state and an increasingly complete operational projection of field-service data. It stores the identifiers required to reconcile BlueFolder records during migration.

### Target ownership

Dataverse becomes the operational source of truth for ARCoM. Customer intake, scheduling, dispatch, technician execution, parts workflow, inventory coordination, closeout, and follow-up should ultimately operate without a BlueFolder dependency.

This is a progressive migration, not a single cutover.

## Migration stages

1. **Projection** — BlueFolder supplies production data; ARCoM apps read/use Dataverse.
2. **Workflow ownership** — ARCoM owns route order, technician workflow, photos/compliance, parts requests, internal notes, exceptions, and other cross-role state.
3. **Record creation** — ARCoM creates customers, service requests, appointments, assignments, and related operational records itself.
4. **Primary operation** — ARCoM becomes primary; BlueFolder synchronization is compatibility/fallback only.
5. **BlueFolder retirement** — remove BlueFolder dependency after required operational, historical, billing, reporting, and migration needs are covered.

## Core domains

### Customer and web scheduling

The future customer-facing website should support service intake and scheduling against real capacity rather than arbitrary open calendar cells. Availability should eventually account for service area, technician availability/skills, appointment windows, existing workload, expected duration, and routing constraints.

A booking creates ARCoM-owned service and appointment records and triggers confirmations/reminders.

### RouteDesk

RouteDesk owns dispatch and routing concerns: capacity, technician assignment, appointment-window constraints, route sequencing, address-aware routing, manual overrides, exceptions, and dispatcher visibility.

FieldDesk consumes dispatched route order; it should not independently invent route sequencing.

### FieldDesk

FieldDesk is the technician execution surface: today's dispatched work, job context, notes, photos, diagnosis, parts requests, time/work evidence, completion, and exception handoff.

### PartsDesk

PartsDesk owns the parts workflow: requests, ownership, research, ordering, ETA/tracking, receiving, DOA/damaged/not-used disposition, readiness, reservation/transfer workflows, and handoff back to dispatch/technicians.

PartsDesk does **not** own the inventory data model.

### Inventory

Inventory is a shared platform domain used by FieldDesk, PartsDesk, quoting, scheduling, and future customer/office workflows. It should support warehouse stock, van/technician stock, reservations, transfers, consumption, on-order quantities, and live availability from the company's inventory system.

This separation allows a technician or quote workflow to ask for live availability without routing every inventory question through PartsDesk.

## Integration direction

Current:

```text
BlueFolder API
      |
      v
ARCoM integration boundary
      |
      v
Dataverse operational projection + workflow state
      |
      +--> FieldDesk
      +--> RouteDesk
      +--> PartsDesk
```

Target:

```text
Website / RouteDesk / FieldDesk / PartsDesk / automation
                         |
                         v
                    Dataverse
                    /       \
             Inventory     external integrations
```

External systems should integrate through explicit boundaries. Apps should not become tightly coupled to BlueFolder-specific schemas or API behavior.

## App strategy

### FieldDesk

Canvas app optimized for phone/tablet and technician task flow. Offline behavior remains a design requirement.

### RouteDesk

Dispatch-focused app with purpose-built route/board experiences where model-driven views alone are insufficient.

### PartsDesk

Parts operations app focused on request/case lifecycle and operational exceptions. Inventory remains a shared domain beneath it.

## Identity

Power Platform / Microsoft Entra identity is the ARCoM application identity. BlueFolder user IDs are migration/integration identities only. Technician records must retain external identifiers while integrations require them, without making those identifiers the permanent user model.

## Data-model principles

1. Model ARCoM business concepts, not BlueFolder screens.
2. Keep external IDs for reconciliation but do not use them as the permanent internal architecture.
3. Separate service request, appointment, assignment, technician, equipment, parts request, inventory, and workflow concepts.
4. Shared domains belong in Dataverse/integration services, not inside one role app.
5. Record source/provenance and synchronization state while BlueFolder coexistence continues.
6. Prefer idempotent synchronization: repeated imports update rather than duplicate.
7. Preserve a clear operational history for dispatch, parts, technician, and customer-facing events.

## Environment strategy

Expected lifecycle:

- Developer environment: individual build/test
- Test environment: integration/UAT
- Production environment: operational deployment

Environment variables and connection references must be solution-aware. Secrets stay outside source control.

## Key risks to prove early

1. BlueFolder coexistence/reconciliation while ARCoM gradually assumes ownership.
2. Scheduling rules and capacity calculation.
3. Address-aware routing and appointment-window feasibility.
4. Inventory-system integration, reservation, and consistency.
5. Attachment/photo storage and offline FieldDesk synchronization.
6. Identity/technician mapping across Entra and temporary external systems.
7. Preventing duplicate records and synchronization loops.
8. Production licensing, security roles, auditability, backup, and environment deployment.
9. Historical-data migration and eventual BlueFolder retirement criteria.
