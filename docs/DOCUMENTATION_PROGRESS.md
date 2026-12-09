# Liwuwut — Documentation Progress Tracker

**Scope:** Product discovery, documentation, specification, and design readiness only.  
**Explicit exclusion:** Software implementation, deployment, and launch execution are not included in this score.  
**Baseline date:** 10 December 2026  
**Current weighted estimate:** 24%  
**Branch:** `main`

## 1. Scoring policy

The overall score is the sum of each workstream's fixed weight multiplied by its accepted completion fraction.

`Overall progress = Σ (workstream weight × accepted completion fraction)`

- Weights are fixed and total exactly 100%.
- A document being created does not mean its workstream is complete.
- Drafting, validation, consistency review, and approval are distinct stages.
- Work earns credit only when its stated acceptance criteria are met and evidence is recorded.
- No workstream is considered complete merely because it has a heading or checklist.
- Rework can reduce a score if a previously accepted section is found to be incorrect or inconsistent.
- Scores are rounded to the nearest whole percentage for reporting; retain underlying estimates in this tracker.
- The scope and weights may change only with an explicit documented reason, not to make progress look higher.

## 2. Fixed workstream weights and baseline

| Workstream | Weight | Estimated completion | Weighted contribution | Current evidence / remaining work |
|---|---:|---:|---:|---|
| Product vision and scope | 10% | 60% | 6.00 | Initial vision and principles drafted. Needs validated target users, launch scope, exclusions, measurable outcomes, and approved positioning. |
| Market and user research | 15% | 20% | 3.00 | Initial desk-based competitor scan drafted. Needs hands-on product walkthroughs, source verification, user/provider interviews, and evidence-backed opportunity analysis. |
| Functional and non-functional requirements | 15% | 30% | 4.50 | Initial requirements drafted. Needs detailed acceptance criteria, edge cases, priorities, traceability, localization and accessibility requirements, and stakeholder validation. |
| Domain model and data design | 15% | 10% | 1.50 | Core domain concepts described in architecture draft. Needs detailed entities, relationships, cardinalities, resource/capacity model, schema versioning, lifecycle ownership, and data dictionary. |
| User journeys and business rules | 15% | 35% | 5.25 | First-pass renter/provider/admin journeys and policy rules drafted. Needs exception flows, state-transition tables, decision rules, service blueprints, and validation. |
| UX, navigation, and visual specifications | 10% | 0% | 0.00 | Not yet produced. Needs information architecture, navigation, screen inventory, wireframes, interaction states, responsive behavior, accessibility, localization, and approved visual direction. |
| Architecture, security, and technical specifications | 10% | 30% | 3.00 | Technology-neutral architecture and high-level security principles drafted. Needs detailed component boundaries, API/event contracts, threat model, permissions matrix, reliability, observability, and technology decision records. |
| Legal, payments, and operating policies | 5% | 15% | 0.75 | Important payment and legal boundaries identified. Needs Ethiopia-specific qualified legal review, payment-provider validation, funds-flow design, privacy/retention policy, tax/accounting and operational procedures. |
| Consistency, traceability, and final approval | 5% | 0% | 0.00 | Not yet performed. Needs cross-document review, requirement-to-design traceability, glossary, open-decision register, acceptance review, and explicit product-definition approval. |
| **Total** | **100%** |  | **24.00%** | **Baseline estimate; not a claim of validated readiness.** |

## 3. Progress interpretation

- **0–19% — Foundation:** Core idea, scope, and initial discovery artifacts are being established.
- **20–39% — Product definition:** Initial requirements, workflows, and conceptual models exist, but significant detail and validation remain.
- **40–59% — Detailed specification:** Main requirements and models are substantially complete; UX and technical detail are being developed.
- **60–79% — Design maturity:** Workflows, data, architecture, UX, and operating policies are detailed and undergoing validation.
- **80–94% — Review and refinement:** Cross-document consistency, traceability, and stakeholder review are the main remaining work.
- **95–99% — Final acceptance:** Only explicitly listed minor corrections or approval actions remain. Do not hold at 99% without naming the actual blockers.
- **100% — Documentation complete:** Every weighted workstream has met its acceptance criteria, evidence is linked, contradictions and critical open decisions are resolved or explicitly accepted, and the user has approved the product-definition package.

## 4. Workstream acceptance criteria

### 4.1 Product vision and scope — 10%
- Clear problem statement supported by research.
- Target segments, personas, geography, languages, and launch scope defined.
- Product value proposition differentiated by evidence.
- In-scope, out-of-scope, and restricted categories documented.
- Objectives and measurable success criteria defined.
- User approval recorded.

### 4.2 Market and user research — 15%
- Competitor and substitute landscape documented with dated sources.
- Key competitors tested directly where possible; marketing claims distinguished from verified behavior.
- Renter, individual-provider, and business-provider research completed.
- User problems, workarounds, willingness-to-use/pay signals, and unmet needs synthesized.
- Opportunity and differentiation hypotheses supported by evidence.
- Research limitations and confidence recorded.

### 4.3 Requirements — 15%
- Functional requirements have IDs, priority, rationale, and testable acceptance criteria.
- Non-functional requirements are measurable where possible.
- Edge cases, failure paths, permissions, and abuse cases covered.
- Requirements are mapped to user journeys and design components.
- Conflicts, assumptions, and unresolved questions are tracked.
- Requirements baseline reviewed and approved.

### 4.4 Domain model and data design — 15%
- Domain glossary and entity definitions complete.
- Entity relationships, cardinalities, ownership, and lifecycle documented.
- Category schemas and safe dynamic-form model specified.
- Exclusive assets, pooled inventory, capacity, schedules, recurring service, and project reservations modeled.
- Pricing and quote snapshots modeled.
- Booking, agreement, payment, handover, return, dispute, and audit records modeled.
- Data classification, retention, and access requirements documented.
- Model reviewed against representative category scenarios.

### 4.5 Journeys and business rules — 15%
- Renter, provider, business-team, and operations journeys documented.
- Main success paths and failure/exception paths covered.
- State machines specify valid transitions, actors, preconditions, and side effects.
- Pricing, availability, cancellation, extension, late return, handover, and dispute rules are unambiguous.
- Payment and agreement states are separated from booking states.
- Policies are consistent and validated with relevant stakeholders.

### 4.6 UX and visual specifications — 10%
- Information architecture and navigation approved.
- Screen inventory covers renter, provider, business, and admin experiences.
- Critical flows have wireframes/prototypes and interaction states.
- Responsive, mobile-first, low-bandwidth, accessibility, and localization behavior specified.
- Design system and visual identity documented.
- Prototype usability feedback incorporated.
- User approval recorded.

### 4.7 Architecture, security, and technical specifications — 10%
- Architecture decision records explain major choices and trade-offs.
- Component boundaries and responsibilities documented.
- API contracts and asynchronous event definitions specified.
- Authentication, authorization, permissions, and audit model specified.
- Threat model covers account takeover, fake listings, document fraud, booking concurrency, payment manipulation, and disputes.
- Reliability, backups, recovery, observability, performance, and scaling requirements specified.
- Technical design is traceable to requirements.

### 4.8 Legal, payments, and operating policies — 5%
- Applicable Ethiopian legal and regulatory questions identified and reviewed by qualified professionals.
- Payment provider capabilities, settlement, refunds, deposits, chargebacks, and reconciliation validated.
- No unsupported escrow/custody claims.
- Privacy notices, data access, retention, deletion, and evidence handling defined.
- Verification, moderation, support, safety, and dispute procedures documented.
- Operational responsibilities and escalation paths defined.

### 4.9 Consistency, traceability, and approval — 5%
- Glossary and canonical terminology complete.
- Requirements map to journeys, domain entities, UX, architecture, and acceptance tests.
- No unresolved contradictions between documents.
- Assumptions, risks, dependencies, and decisions have owners/status.
- Final document index and version history are complete.
- User reviews and approves the documentation package.

## 5. Reporting format for every progress update

Every meaningful update should report:
1. **Overall documentation progress:** X% / 100%.
2. **Change since last report:** +Y percentage points, or no change with reason.
3. **Workstream table:** fixed weight, current completion, weighted contribution, and evidence.
4. **Completed since last update:** links to commits/documents and what acceptance criteria were met.
5. **Current work:** concrete deliverables being produced.
6. **Blockers and decisions needed:** only real blockers; do not disguise unfinished work.
7. **Next milestone:** the specific evidence needed to raise the next workstream score.

## 6. Current next milestone

Complete the detailed domain model and rental resource model. This is foundational because a single exclusive car, a fleet of cars, a crane with an operator, a boat trip with passenger capacity, and recurring school transport cannot safely share a simplistic "listing + start date + end date" model.

Deliverables:
- Domain glossary and entity relationship diagram.
- Resource/inventory type taxonomy.
- Category schema and versioning specification.
- Availability and reservation rules.
- Pricing and quote model.
- Booking/agreement/payment state separation.
- Representative scenario walkthroughs.

## 7. Change log

| Date | Overall | Change | Evidence |
|---|---:|---|---|
| 2026-12-10 | 24% | Initial weighted baseline established from the first documentation drafts. | Repository vision, requirements, architecture, business rules, market scan, roadmap, and user journeys. |

## 8. Important boundary

**100% means the product documentation and design package is complete and approved.** It does not mean code is implemented, tested, deployed, legally certified, or commercially launched. Those belong to separate future progress trackers and must never be mixed into this score.
