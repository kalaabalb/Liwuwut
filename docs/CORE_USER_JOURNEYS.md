# Liwuwut — Core User Journeys

**Status:** First-pass service blueprint; validate with renters and providers before design sign-off.

## 1. Renter journey: discover to completed rental

1. **Discover:** Browse categories or search by need, location, date, duration, capacity, and relevant attributes.
2. **Compare:** Review listing details, provider identity/check scope, availability, included services, restrictions, reviews, and full pricing terms.
3. **Ask or request:** Ask a question or submit a booking request with dates/schedule, quantity, route/location, options, and intended use where required.
4. **Receive decision:** Provider accepts, declines, or requests clarification. Any changed quote is shown before acceptance.
5. **Review agreement:** Read the exact asset/service, dates, price, deposit, cancellation, handover, late charges, return, and dispute terms.
6. **Consent and pay:** Accept the agreement and pay through a supported payment provider. Booking confirmation depends on the configured payment and provider rules.
7. **Handover / service start:** Meet, collect, receive delivery, or begin the scheduled service. Review the condition and handover record; report a mismatch before confirming.
8. **Use:** View booking details and contacts; request changes or an extension before the agreed end.
9. **Return / completion:** Record return condition, accessories, readings, or service completion.
10. **Resolve exceptions:** If there is damage, non-delivery, an overrun, or a payment issue, open a case and provide evidence.
11. **Review:** After an eligible completed rental, rate the experience and leave feedback.

### Renter exceptions to design
- Listing becomes unavailable while a request is pending.
- Provider does not respond before request expiry.
- Provider changes price or proposes a substitute asset.
- Payment is pending, duplicated, failed, or confirmed late.
- Customer arrives and asset/service differs from listing.
- Handover evidence is contested or one party is absent.
- Extension is declined or conflicts with the next reservation.
- Return is late, condition is disputed, or provider does not acknowledge return.
- Customer requests cancellation or refund.
- Network disconnects during payment or confirmation.

## 2. Provider journey: onboard to settlement

1. **Create provider profile:** Register as an individual or organization and provide required contact information.
2. **Verify authority:** Submit identity, business, ownership, or authorization evidence appropriate to the provider and category.
3. **Set up operations:** For a business, create authorized staff roles, branches, and asset/inventory groups.
4. **Choose category:** Select an existing category or request a new category/template from the platform.
5. **Create listing:** Complete the versioned dynamic form, upload public media, set location, define what is included, and disclose restrictions.
6. **Configure rental model:** Choose pricing basis, minimum/maximum duration, availability, capacity, buffers, booking mode, deposits if permitted, and cancellation terms.
7. **Submit and publish:** Pass validation and moderation. Correct rejected or incomplete fields.
8. **Manage demand:** Receive questions and requests, inspect dates/capacity, quote, accept, decline, or ask for clarification.
9. **Agree and confirm:** Review the final agreement and ensure the renter has accepted the same terms.
10. **Prepare handover:** Prepare the asset/service, confirm condition and included items, and coordinate pickup/delivery/route.
11. **Start rental:** Complete the handover record and follow the agreed rental scope.
12. **Manage active rental:** Respond to extension requests and report incidents or material changes.
13. **Close rental:** Record return or service completion and raise evidence-based claims within policy windows.
14. **Settlement and reporting:** Review payment/settlement status, refunds or deductions, and booking history; reconcile with provider records.

### Provider exceptions to design
- Verification rejected, expired, or awaiting more evidence.
- Listing moderation rejects a claim, photo, or category.
- Provider has overlapping requests or stale availability.
- Asset is damaged or under maintenance after accepting a booking.
- Renter does not arrive or fails to pay.
- Provider must cancel due to safety or operational issue.
- Handover or return evidence is disputed.
- Provider believes a chargeback, refund, or deduction is incorrect.
- Staff member leaves the business or loses authorization.

## 3. Operations journey: protect marketplace integrity

1. Review new provider and business applications.
2. Check evidence against the published verification checklist.
3. Approve, reject, or request more evidence with reason codes.
4. Review listings and category schema changes.
5. Monitor reports, suspicious behavior, payment exceptions, and safety incidents.
6. Assign disputes to authorized, conflict-aware reviewers.
7. Collect both parties' evidence and responses.
8. Apply documented policy, record reasoning, and notify parties.
9. Handle appeal/review where available.
10. Audit privileged actions and monitor operational metrics.

## 4. Key screens implied by the journeys

### Renter
- Home/discovery, category browse, search results, filters/map, listing details, provider profile, quote, booking request, agreement review, payment result, booking timeline, handover/return, extension request, dispute case, reviews, account/settings.

### Provider
- Provider onboarding, verification status, business/team management, listing manager, dynamic listing editor, availability/calendar, pricing configuration, requests inbox, booking details, agreement, handover/return checklist, active rentals, disputes, payment/settlement history, analytics.

### Operations/admin
- Operations dashboard, provider verification queue, evidence viewer, listing moderation, category/schema builder, booking lookup, payment exception/reconciliation queue, dispute queue, policy editor, audit log, support tools.

## 5. Critical design principles

- Show the user the next required action and current state; do not expose internal state codes.
- Keep booking, agreement, and payment states distinct but explain how they relate.
- Never present a pending external payment as paid.
- Do not silently alter an accepted quote or agreement.
- Make evidence capture proportionate to category risk and user effort.
- Provide clear recovery paths for network failures and interrupted tasks.
- Protect private documents and contact details with least-privilege access.
- Design accessible, localized, mobile-first flows with responsive web support.

## 6. Journey validation questions

For interviews and usability testing:
- How do people currently discover and compare rentals?
- What information do they need before contacting a provider?
- What are the most common misunderstandings about price, duration, deposits, and included services?
- How do providers currently track inventory, availability, maintenance, and repeat customers?
- What proof is normally exchanged at handover and return?
- What happens when an asset is late, damaged, unavailable, or not as promised?
- Which steps should be instant and which require human confirmation?
- What payment methods are actually used for each category and transaction size?
- Which app steps are difficult on low-end phones or unreliable networks?
- Which workflows are essential for a first pilot, and which can remain manual initially?
