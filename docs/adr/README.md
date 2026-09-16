# Architecture decision records

One record per decision that is expensive to reverse. Smaller calls go in the [decisions log](../decisions-log.md).

| # | Decision | Status |
| --- | --- | --- |
| [1](0001-modular-monolith.md) | One codebase, one application, strict module boundaries | Proposed |
| [2](0002-tenant-isolation-with-row-level-security.md) | Postgres row-level security isolates tenants, behind one `TenantDb` | Proposed |
| [3](0003-server-side-sessions.md) | Server-side sessions in cookies, not JWTs | Proposed |
| [4](0004-background-jobs-and-outbox.md) | BullMQ jobs fed by a transactional outbox | Proposed |
| [5](0005-workflows-as-data.md) | Workflows are per-project data, with append-only ticket history | Proposed |
| [6](0006-search-in-postgres.md) | Search and lists stay in Postgres, with keyset pagination | Proposed |
| [7](0007-public-api-versioning-and-rate-limits.md) | A separate, versioned public API with rate limits in Redis | Proposed |
| [8](0008-billing-provider-port.md) | Billing sits behind a provider port and an idempotent webhook inbox | Proposed |

## Writing one

Copy the headings from any record: Context, Decision, Alternatives, Consequences, Revisit when. Give the next
number, open a pull request, and ask the owners of the affected domains to review.

An accepted record is not rewritten. If a decision changes, add a new record and mark the old one
"Superseded by N".
