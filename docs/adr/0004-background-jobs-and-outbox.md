# ADR 4: BullMQ jobs fed by a transactional outbox

- **Status:** Proposed, 2026-09-15
- **Deciders:** Hana Kobayashi, Marta Lindqvist, Priya Raman

## Context

Assigning a ticket should notify the assignee. Postgres and Redis cannot commit together. If we enqueue before
the commit, a rollback notifies people about something that never happened. If we enqueue after it, a crash in
between loses the notification with no trace.

## Decision

- A service that changes data writes a row to `outbox_events` in the same transaction.
- A relay in the worker claims unpublished rows in batches with `FOR UPDATE SKIP LOCKED`, adds them to BullMQ, and
  marks them published.
- Delivery is **at least once**. Every handler must be idempotent, normally through a unique key such as
  `(event_id, recipient_id)`.
- Failed jobs retry five times with exponential backoff, then stay in the failed set for inspection.
- Payloads carry ids and a `schema_version`, not whole records. Handlers load current data.
- Jobs that do not come from a data change, such as nightly cleanup, use BullMQ directly.

## Alternatives

- **Enqueue directly after commit.** Much simpler, and it loses events when a process dies at the wrong moment.
  Acceptable for a cache refresh, not for billing.
- **Postgres as the queue.** Removes Redis and this problem with it. We need Redis for rate limits anyway, and
  BullMQ gives us retries, delays and concurrency control.
- **Change data capture.** Reliable, but too much to operate for a team of nine.

## Consequences

- An event exists exactly when its change was committed.
- Notifications lag by up to the relay interval, one second by default.
- The outbox grows. A nightly job deletes rows published more than seven days ago.
- Order is not guaranteed. A handler that needs it must compare versions.
- The relay reads all tenants' rows, so it uses the system role from ADR 2. Handlers then enter the tenant's
  context.

## Revisit when

Relay lag is regularly above five seconds, or handlers need strict ordering.
