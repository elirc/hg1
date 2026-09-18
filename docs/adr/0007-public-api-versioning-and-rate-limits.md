# ADR 7: A separate, versioned public API with rate limits in Redis

- **Status:** Accepted, 2026-09-18
- **Deciders:** Noah Fischer, Marta Lindqvist, Priya Raman

## Context

Our web app changes daily and always runs against a matching server. Customers' integrations may not change for
years. One API cannot serve both well.

## Decision

- `/internal/*` serves the web app. It uses sessions, carries no compatibility promise and is not documented.
- `/api/v1/*` serves customers. It uses API keys, has its own request and response types, and publishes OpenAPI.
- Both call the same domain services. Only the edge differs.
- **Versioning:** in the URL. Within v1 we may add fields and endpoints. Removing, renaming or changing the meaning of
  anything needs v2. Old behaviour is announced with `Deprecation` and `Sunset` headers.
- **Keys:** shown once and stored as a hash. A key belongs to an organization and has scopes such as `tickets:read`.
- **Limits:** a token bucket per key, kept in Redis and updated by one Lua script. The refill rate depends on the plan.
  Responses carry `RateLimit-*` headers, and a refusal is a 429 with `Retry-After`.
- **If Redis is down, requests are allowed** and an error is logged. The limiter protects capacity; it is not a
  security control.
- `POST` accepts an `Idempotency-Key`, remembered for 24 hours.

## Alternatives

- **One API for both.** Less code. Either the web app becomes slow to change or customers' scripts break.
- **Version in a header.** Cleaner URLs, but harder to see in logs and to try in a browser.
- **Fixed-window counters.** Simpler, but allow double the limit across a window boundary.
- **Refusing requests when Redis is down.** Turns a cache outage into an API outage.

## Consequences

- Some types look duplicated between internal and public. That is the point: they change for different reasons.
- A contract test compares the generated OpenAPI file with the committed one, so a breaking change shows up in review.

## Revisit when

We need v2, or a customer needs OAuth instead of keys.
