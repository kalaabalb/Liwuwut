# Liwuwut — Conceptual System Architecture

**Status:** Technology-neutral architecture draft. Technology selection is intentionally deferred.

## 1. Architecture goals
- Support many categories without separate booking systems.
- Keep inventory, booking, agreements, and money records consistent.
- Configure category forms safely as data.
- Isolate external payment, identity, messaging, maps, and media providers.
- Enforce business rules and authorization on trusted server-side components.
- Make important decisions auditable and recoverable.

## 2. Context diagram
```mermaid
flowchart LR
  R[Renter] --> C[Customer app / web]
  P[Individual or business provider] --> W[Provider workspace]
  O[Operations team] --> A[Admin workspace]
  C --> API[Platform API]
  W --> API
  A --> API
  API --> DB[(Platform data)]
  API --> PAY[Licensed payment partner]
  API --> ID[Identity / verification services]
  API --> MSG[Notification services]
  API --> MAP[Maps / geocoding]
  API --> MEDIA[Media storage]
```

## 3. Domain modules
1. Identity, sessions, roles, permissions, organizations.
2. Provider onboarding, verification cases, evidence references.
3. Category tree, schema definitions, safe field types, versions.
4. Catalog, listings, rentable resources, media, moderation.
5. Pricing strategies, quote calculation, fee/tax rules, quote snapshots.
6. Availability calendars, capacity, resource reservation.
7. Booking requests, approvals, cancellations, lifecycle.
8. Agreement templates, accepted versions, amendments.
9. Payment intents, provider references, refunds, settlement, reconciliation.
10. Handover, condition reports, active rental, extensions, returns.
11. Reviews, reports, disputes, evidence, appeals.
12. Notifications and communication preferences.
13. Admin policy, audit events, and operational reporting.

## 4. Core concepts
- **Category:** Controlled classification and policy context.
- **Schema version:** Immutable version of category fields and validation.
- **Listing:** Offer with category attributes, pricing, terms, and location.
- **Resource:** Actual asset, quantity, capacity, or service unit reserved.
- **Provider:** Individual or organization authorized to publish.
- **Quote:** Time-bounded calculation snapshot.
- **Booking:** Request and commitment for a period, schedule, trip, or project.
- **Agreement:** Accepted terms tied to a booking.
- **Payment:** External-provider transaction record.
- **Handover/return record:** Evidence of delivery, commencement, condition, and completion.
- **Dispute:** Structured case with evidence and decision history.

## 5. Dynamic category schema
A schema contains stable field keys, localized labels, help text, allowlisted types, required flags, validation constraints, options, units, search indexing policy, sensitivity classification, and schema version.

Published versions are immutable. Changes create new versions; existing listings remain interpretable against their original schema until explicitly migrated. The schema engine rejects executable expressions, unsafe HTML, unsupported types, excessive nesting, and unreasonable field counts. Category configuration cannot override authorization, payment, or platform policy.

## 6. Resource and availability model
Different rentals consume different inventory:
- Exclusive asset: one car or crane.
- Pooled inventory: several equivalent tools.
- Capacity per time slot: venue occupancy or equipment capacity.
- Scheduled departure: bus or boat trip seats.
- Recurring schedule: school transport on selected days.
- Project window: equipment reserved for a project duration.

Reservations must atomically reserve the underlying resource or capacity. A listing alone is not enough to prevent double booking.

## 7. Pricing
Pricing strategies include time-based, quantity-based, trip/route, distance, recurring schedule, and project/negotiated quote. A quote records inputs, quantities, pricing-rule version, currency, line items, fees, taxes where applicable, deposit, discount, and total. Revalidate at confirmation and preserve the accepted snapshot. The client is never authoritative for price.

## 8. Illustrative booking lifecycle
```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Requested
  Requested --> Accepted
  Requested --> Declined
  Requested --> Cancelled
  Accepted --> AgreementPending
  AgreementPending --> Confirmed
  AgreementPending --> Cancelled
  Confirmed --> Handover
  Handover --> Active
  Active --> ExtensionRequested
  ExtensionRequested --> Active
  Active --> ReturnReview
  ReturnReview --> Completed
  ReturnReview --> Disputed
  Active --> Overdue
  Overdue --> ReturnReview
  Disputed --> Completed
```
This is illustrative, not the final state machine. Every transition needs allowed actors, preconditions, timeouts, payment conditions, and audit events. Payment state is separate from booking state.

## 9. Payment boundaries
Use provider adapters for licensed payment partners. Verify signed callbacks server-side; use idempotency; store external references and normalized status; reconcile provider reports; separate customer charge, fees, refunds, deposits, and provider settlement in records. Handle asynchronous and out-of-order events. Do not implement an internal wallet or assume custody of funds.

## 10. Consistency and reliability
- Transactions for booking state and inventory reservation where supported.
- Persistence-level overlap/capacity constraints.
- Idempotent booking and payment commands.
- Durable event publication through an outbox or equivalent.
- Authenticated, validated external callbacks.
- Immutable audit history for material decisions.
- Retry and compensating-action design for cross-system workflows.

## 11. Security and privacy
Separate public listing data from identity, ownership, payment, and dispute evidence. Enforce object-level authorization. Use short-lived protected links for private documents. Keep sensitive data out of logs. Define retention, deletion, legal hold, and export processes. Threat-model account takeover, fake listings, document fraud, payment manipulation, collusion, and dispute abuse.

## 12. Deployment approach
A modular monolith is an initial hypothesis until actual usage and team constraints justify service separation. Keep domain boundaries and integration adapters explicit. Choose framework, database, hosting, search, and CI/CD only after requirements, skills, costs, and operations are assessed.

## 13. Technical decisions pending
Backend and frontend frameworks; mobile strategy; database; API style; authentication; payment partner; media storage; search/geospatial; notifications; hosting; monitoring; backup/recovery; privacy and data-residency requirements.
