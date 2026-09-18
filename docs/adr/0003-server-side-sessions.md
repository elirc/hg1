# ADR 3: Server-side sessions in cookies, not JWTs

- **Status:** Accepted, 2026-09-18
- **Deciders:** Devon Okafor, Marta Lindqvist, Sofia Marin

## Context

The web app needs login that can be ended at once: when a user logs out, resets a password, or is removed from an
organization. Customers' scripts need a different credential, covered in ADR 7.

## Decision

- On login, create 32 random bytes. Store the SHA-256 hash in `sessions` and send the raw value in a cookie that is
  `HttpOnly`, `Secure`, `SameSite=Lax` and prefixed `__Host-`.
- Every request looks the session up. Sessions last 30 days, slide while used, and stop after 90 days in any case.
- State-changing requests must also carry an `Origin` we recognise.
- The session identifies a person, not an organization. The organization comes from the `X-Org-Id` header, and
  membership is checked on every request, so removing a member takes effect on their next request.
- Passwords are hashed with argon2id.

## Alternatives

- **JWT access token plus refresh token.** Saves a lookup per request, but a token stays valid until it expires. A
  deny list fixes that and brings the lookup back.
- **Sessions in Redis.** Faster, but losing Redis would log everyone out, and "show my active sessions" would need
  a second index. A primary-key lookup in Postgres is cheap enough.

## Consequences

- Logout, password reset and removal take effect immediately.
- Each request makes one or two extra indexed reads.
- `last_seen_at` would cause a write per request, so it is updated at most every five minutes.
- Plain HTTP on localhost cannot use the `__Host-` prefix everywhere, so the cookie name depends on configuration.

## Revisit when

Session lookups show up in database load, or a native app needs login.
