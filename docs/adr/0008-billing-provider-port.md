# ADR 8: Billing behind a provider port and an idempotent webhook inbox

- **Status:** Proposed, 2026-09-16
- **Deciders:** Luke Brennan, Devon Okafor, Marta Lindqvist

## Context

Trackwise charges per seat. The payment provider is a mock, but it should behave like a real one: it is slow, it
sometimes fails, and its webhooks arrive late, twice, or out of order.

## Decision

- Billing talks to a `PaymentProvider` interface. `MockPaymentProvider` implements it and sends signed webhooks to
  our endpoint through the queue, with configurable delay, duplication and reordering.
- **The provider owns payment state; we own entitlements.** `subscriptions` is our copy, changed only by webhooks and a
  daily reconciliation job.
- The webhook endpoint verifies the HMAC signature and timestamp on the raw body, inserts the event into
  `billing_webhook_events`, and returns 200. A job does the work. The unique `provider_event_id` makes duplicates
  harmless.
- Before applying an event, compare its time with the last one applied, and ignore older ones.
- Seats are active members. Accepting an invite takes a row lock on the subscription, counts, and refuses at the limit.
- A failed payment starts a 14-day grace period, then the organization becomes read-only. Data is never deleted for
  non-payment.
- Amounts are integer minor units.

## Alternatives

- **Handle webhooks inside the request.** Fewer moving parts, but a slow handler makes the provider retry, and a crash
  halfway leaves partial state.
- **Trust the response of our own API call and skip webhooks.** Misses everything that happens on the provider's side,
  such as a card failing at renewal.
- **Call the provider's API to check entitlements.** Always correct, and every page load depends on another company.

## Consequences

- After checkout, the plan may take a moment to change. The UI shows "confirming payment" and polls.
- The row lock serializes invite acceptance within one organization, which is rare enough not to matter.
- Replaying a stored event is a normal operation, useful in incidents.

## Revisit when

We connect a real provider, or need usage-based prices.
