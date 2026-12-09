# Liwuwut — Product Requirements

**Status:** Initial baseline for discovery. P0 is foundational; P1 is important; P2 is later. Requirements need user, legal, and operational validation.

## 1. Accounts and organizations
- **P0:** Users can register, authenticate, recover access, and manage profiles.
- **P0:** A person can be both renter and provider, subject to provider onboarding.
- **P0:** Business accounts represent organizations and authorized team members.
- **P0:** Permissions are enforced server-side at resource level.
- **P1:** Business roles can be scoped to listings, bookings, operations, and finance.

## 2. Provider onboarding and verification
- **P0:** Providers submit required identity and contact information.
- **P0:** Ownership or authority evidence is collected when applicable.
- **P0:** Businesses submit registration and relevant permits where required.
- **P0:** Verification states distinguish pending, approved, rejected, expired, and suspended.
- **P0:** A badge states what was checked; it must not imply a guarantee beyond that scope.
- **P1:** Higher-risk categories require additional evidence or manual review.

## 3. Categories and dynamic forms
- **P0:** Authorized staff can create and manage a category hierarchy without code deployment.
- **P0:** Category schemas define field key, label, help text, type, options, validation, units, visibility, and required status.
- **P0:** Providers create listings through the applicable schema.
- **P0:** Each listing records the schema version used.
- **P0:** Only allowlisted field types and safe validation expressions are supported. Never execute provider-supplied code or arbitrary HTML.
- **P1:** Reusable field groups, conditional visibility, schema preview, versioning, and rollback.
- Candidate types: text, long text, integer, decimal, currency, date, time, duration, single/multi-select, boolean, measurement with unit, location, and media.

Examples are category-specific, not universal hardcoded fields: vehicle make/model/seats; property rooms/facilities; equipment capacity/power; boat passenger capacity/captain; transport route/stops/schedule.

## 4. Listings and inventory
- **P0:** Providers create, preview, edit, submit, pause, and deactivate listings.
- **P0:** Listings contain category, description, location, media, attributes, terms, pricing, and availability.
- **P0:** Moderation states include draft, pending, published, rejected, suspended, and archived.
- **P0:** Ineligible or unavailable listings cannot be booked.
- **P1:** Fleets, inventory groups, branches, and controlled listing duplication.

A listing is not always the inventory unit. It may map to one exclusive asset, multiple equivalent assets, pooled quantity, capacity per time slot, a scheduled trip, or a recurring service.

## 5. Pricing and quotes
- **P0:** Support hourly, daily, weekly, monthly, per-unit, per-trip, route/distance, recurring, and project-based pricing as configured.
- **P0:** Quotes are calculated and validated server-side.
- **P0:** Show currency, quantity, time zone where relevant, line items, fees, taxes where applicable, deposit, and total before commitment.
- **P0:** Configure minimum/maximum duration, lead time, and buffer periods where relevant.
- **P1:** Seasonal prices, discounts, and negotiated quotes with clear approval rules.
- **P0:** Preserve the accepted quote and pricing-rule version for audit.

## 6. Availability and booking
- **P0:** Providers define availability and blocked periods.
- **P0:** Search supports category, location, date, price, capacity, and relevant category attributes.
- **P0:** Booking mode supports request-to-book and optionally instant booking under policy.
- **P0:** Requests record period/schedule, quantity, route/location if relevant, selected options, and quote snapshot.
- **P0:** Providers can accept, decline, or request clarification.
- **P0:** Server validates all state transitions and prevents overlapping exclusive reservations or capacity overbooking.
- **P1:** Map discovery and saved searches.

## 7. Agreements
- **P0:** Both parties review the terms before binding confirmation/payment.
- **P0:** Agreements cover parties, asset/service, period, price, deposits, included services, handover/return, cancellation, late charges, and responsibilities as applicable.
- **P0:** Material changes require explicit renewed consent.
- **P0:** Record accepted agreement version, parties, and timestamp with integrity controls.
- **P0:** Obtain local legal review; do not assume click acceptance is sufficient in every case.
- **P1:** Approved category-specific clauses.

## 8. Payments and settlement
- **P0:** Integrate only enabled payment methods through approved providers.
- **P0:** Verify payment status using trusted server-to-server/provider evidence, never a client success screen.
- **P0:** Record transaction references, amount, currency, normalized status, refunds, and reconciliation.
- **P0:** Use idempotency for payment operations and handle delayed/duplicate callbacks.
- **P0:** Do not claim escrow or custody of funds without an authorized arrangement.
- **P0:** Disclose settlement timing and conditions before payment.
- **P1:** Deposits and multiple providers only when legal, accounting, and partner processes permit.

## 9. Handover, active rental, extension, return
- **P0:** Record pickup/delivery/service commencement, timestamp, condition, accessories, readings, and evidence where relevant.
- **P0:** Model scheduled, confirmed, active, completed, cancelled, overdue, and disputed states.
- **P0:** Renters can request extensions; extension requires provider approval, availability and price validation, consent, and any required payment.
- **P0:** Late charges must be disclosed in advance, agreed, proportionate, and lawful.
- **P0:** Return or service completion can be documented by both parties.
- **P1:** Evidence-based damage claims and appeals.

## 10. Reviews, support, disputes
- **P0:** Only eligible participants can review.
- **P0:** Users can report listing, provider, safety, payment, and booking issues.
- **P0:** Cases include status, assigned reviewer, evidence, timestamps, outcome, and audit trail.
- **P0:** Staff actions follow permissions; material decisions follow published policy and provide a review path.
- **P1:** Structured review dimensions and support service-level targets.

## 11. Notifications and administration
- **P0:** Transactional notifications cover booking, agreement, payment, handover, extension, return, and dispute events.
- **P0:** Admin tools manage categories, schema versions, verification, moderation, reports, and policies.
- **P0:** Privileged actions are audited; private evidence is not exposed unnecessarily.
- **P1:** In-app messaging with abuse reporting and retention controls.

## 12. Non-functional requirements
- **Security:** least privilege, secure sessions, validation, encryption in transit, secret protection, rate limits, security tests.
- **Privacy:** minimization, purpose limitation, retention, deletion, and access controls.
- **Reliability:** durable booking/payment state, idempotent integrations, backups, recovery, and monitoring.
- **Consistency:** prevent double booking and invalid concurrent transitions.
- **Performance:** measurable targets set after load assumptions and baseline tests.
- **Scalability:** clear boundaries between catalog, booking, payments, media, and integrations.
- **Accessibility:** keyboard support, contrast, labels, error descriptions, assistive technology.
- **Localization:** Ethiopian language support, configurable currency, time zones, and date/calendar handling.
- **Connectivity:** resilient network handling; never display unconfirmed offline actions as successful.
- **Maintainability:** automated tests, documented APIs, versioned schemas, and migrations.

## Explicitly out of scope until validated
Platform-operated escrow/custody, guaranteed insurance, automated legal judgments, unrestricted regulated goods/services, unreviewed contract clauses, and autonomous AI approval of identity, ownership, disputes, or financial claims.
