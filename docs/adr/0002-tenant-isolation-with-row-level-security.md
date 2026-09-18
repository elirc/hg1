# ADR 2: Postgres row-level security isolates tenants, behind one `TenantDb`

- **Status:** Accepted, 2026-09-18
- **Deciders:** Marta Lindqvist, Devon Okafor, Tomas Herrera

## Context

All organizations share one database. The worst bug we could ship is showing one customer another's tickets.
There will be hundreds of queries, written by nine people, some in raw SQL. If isolation depends on each of them
remembering `WHERE org_id = …`, one will eventually forget.

## Decision

Isolation is enforced in **one place**: a row-level security policy on every tenant table, bound to the session by
one class, `TenantDb`.

```ts
await tenantDb.run(orgId, async (tx) => {
  return tx.ticket.findMany({ where: { projectId } }); // only this organization's rows can come back
});
```

- `run` opens a transaction and calls `set_config('app.org_id', $1, true)`. The value ends with the transaction, so a
  pooled connection cannot carry it into the next request.
- Every tenant table has the same policy, for reads and writes, with `FORCE ROW LEVEL SECURITY`:

  ```sql
  USING      (org_id = (SELECT nullif(current_setting('app.org_id', true), '')::uuid))
  WITH CHECK (org_id = (SELECT nullif(current_setting('app.org_id', true), '')::uuid))
  ```

- The application connects as `trackwise_app`, which cannot bypass policies. Migrations use a separate owner role.
- `SystemDb` connects as `trackwise_system`, which can bypass them. It exists for lookups made before an
  organization is known (login, invite links, API keys), the outbox relay, the webhook inbox and seeds. ESLint allows only
  those modules to import it.
- The raw Prisma client is not exported from `packages/db`.
- A CI test reads the Postgres catalogue and fails if a table has no policy and is not on the exceptions list in the
  [data model](../data-model.md).

## What we checked first

On PostgreSQL 18, with 60,000 tickets across 50 organizations:

| Question | Result |
| --- | --- |
| Query with no organization set | 0 rows |
| Query inside `run` | Only that organization's rows |
| After commit, on the same connection | 0 rows. The setting becomes an empty string, not null, so without `nullif` the cast to `uuid` fails |
| Is a list query still served from its index? | Yes, an index-only scan |
| Is full-text search still served from its index? | **No.** See consequences |

## Alternatives

- **A Prisma extension that adds `orgId` to every query.** No transaction per request, and easy to test. It does not
  see `$queryRaw`, which search and reporting need, and it is easy to miss on nested writes.
- **A schema or a database per tenant.** Strongest isolation. Every migration then runs once per customer, and
  connection pooling gets much harder.
- **Code review and lint alone.** This is what the decision exists to avoid.

## Consequences

- Forgetting a filter returns nothing instead of leaking data. Mistakes show up as empty pages, which are confusing the
  first time you meet one.
- **Row-level security isolates tenants. It does not check permissions.** Whether this user may do this action is still
  decided by guards and services.
- Every tenant query runs in a transaction, which holds a connection. Do not call the network inside `run`.
- Foreign key checks bypass policies, so tenant foreign keys include `org_id`.
- Postgres must apply the policy before any operator that could leak data through errors or timing. The text match
  operator `@@` is not marked as leakproof, so under a policy it cannot be used to search the text index.
  [ADR 6](0006-search-in-postgres.md) deals with this.

## Revisit when

A customer requires physical separation, or holding a transaction per request exhausts connections.
