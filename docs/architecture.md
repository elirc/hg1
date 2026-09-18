# Architecture

Status: accepted, 2026-09-18. Owner: Marta Lindqvist (Staff, Platform).

This page says how Trackwise fits together and which rules hold everywhere. The reasons behind the larger
choices are in the [ADRs](adr/README.md). Table-level detail is in the [data model](data-model.md).

## What we are building

Trackwise is a work tracker sold per seat to software teams. An organization signs up, invites people, creates
projects, and moves tickets through workflows it can change. Other systems read and write tickets through a
public REST API.

What shapes the design:

| Requirement | Consequence |
| --- | --- |
| Many organizations share one deployment | Tenant isolation is a property of the database session, not of each query ([ADR 2](adr/0002-tenant-isolation-with-row-level-security.md)) |
| Large tenants have tens of thousands of tickets | Keyset pagination and planned indexes on every list ([ADR 6](adr/0006-search-in-postgres.md)) |
| Notifications and billing must not be lost when a process dies | Transactional outbox in front of the queue ([ADR 4](adr/0004-background-jobs-and-outbox.md)) |
| Customers build on the API | Its contract is separate from the one our web app uses ([ADR 7](adr/0007-public-api-versioning-and-rate-limits.md)) |
| Nine engineers work at the same time | Strict module boundaries inside one deployable codebase ([ADR 1](adr/0001-modular-monolith.md)) |

Out of scope: real email delivery, real card payments, real file storage, single sign-on, mobile apps,
real-time collaboration, and more than one region.

## System view

```mermaid
flowchart LR
  browser["Web app<br/>React + Vite"] -->|"/internal, session cookie"| api
  client["Customer scripts"] -->|"/api/v1, API key"| api
  provider["Mock payment provider"] -->|"signed webhooks"| api
  api["API process<br/>NestJS"] --> pg[("PostgreSQL")]
  api -->|"rate limits, enqueue"| redis[("Redis")]
  worker["Worker process<br/>NestJS + BullMQ"] --> pg
  worker -->|"consume jobs"| redis
  worker --> mail["Mock mailer<br/>email_messages table"]
  api --> files["Mock object storage<br/>local volume"]
```

The API and the worker are the same NestJS application with two entry points. They share modules and deploy
together, but scale and fail separately.

## Repository layout

```
apps/
  api/            NestJS. src/main.ts (HTTP) and src/worker.ts (jobs)
    src/modules/<domain>/   one folder per domain, see the domain map
    src/platform/           tenancy, config, logging, errors, queue, health
  web/            React + Vite single-page app
packages/
  db/             Prisma schema, migrations, TenantDb, seed scripts
  contracts/      Zod schemas and types shared by api and web
  ui/             Shared React components and design tokens
  config/         ESLint, TypeScript and Jest presets
e2e/              Playwright tests
docs/             This folder
```

Dependencies point one way: `apps` may import `packages`; packages never import apps. `contracts` imports
nothing from the workspace, so the web app can never pull in server code.

## Module rules

Each domain is one NestJS module.

1. **A module owns its tables.** Other modules do not query them. They call the owning module's service, or
   react to its events.
2. **A module exports a facade.** Only what is in the module's `index.ts` may be imported from outside. ESLint
   enforces it.
3. **Calls go down the dependency graph; events go up.** Tickets may call Projects. Tickets never calls
   Notifications; it emits `ticket.assigned`, and Notifications listens.
4. **Reporting reads are an exception.** Admin and Search may read across domains through read-only queries,
   kept in one `queries/` folder per module so they are easy to find.

## Life of a request

A member drags a ticket to "Done":

1. `PATCH /internal/tickets/:id` arrives with a session cookie. Middleware attaches a request id.
2. `SessionGuard` loads the session and the user.
3. `OrgContextGuard` reads the organization from the `X-Org-Id` header, checks that the user is an active member,
   and stores `{ orgId, userId, role }` in request context.
4. `PermissionGuard` checks the permission declared on the route, for example `@RequirePermission('ticket:update')`.
   A route with no declaration is refused at startup, unless it is marked `@Public()` or `@AnyMember()`.
5. The body is validated with the Zod schema from `contracts`.
6. The service opens `TenantDb.run(orgId, async (tx) => …)`. That starts a transaction and binds the
   organization to the database session. From here Postgres refuses rows from any other tenant.
7. In that transaction the service checks that the workflow allows the move, updates the ticket with an optimistic
   version check, appends to `ticket_activity`, and writes `ticket.status_changed` to `outbox_events`.
8. The transaction commits and the response goes out.
9. The worker's outbox relay publishes the event to BullMQ. Notification handlers create in-app rows and mock
   emails. Handlers are idempotent, because a job can run more than once.

## Cross-cutting concerns

**Permissions.** Roles are `owner`, `admin`, `member` and `guest`. The role-to-permission table lives in
`contracts`, so the UI hides what the API will refuse. The API is the authority. Guests see only projects they
were added to.

**Errors.** Services throw typed domain errors. One exception filter maps them to
`{ error: { code, message, details, requestId } }`. A resource in another tenant is a 404, never a 403, so ids
cannot be probed.

**Validation.** Zod schemas in `contracts` are the source for request types, runtime checks and the public
OpenAPI document.

**Configuration.** Environment variables are parsed once at boot with Zod. A missing value stops the process
with a readable message.

**Logging.** JSON lines carrying `requestId`, `orgId`, `userId` and, for jobs, `jobId`. Never log tokens,
passwords, API keys or comment bodies.

**Feature flags.** Boolean flags with a default and an optional override per organization, stored in Postgres.
Every flag has an owner and a removal date.

**Time.** Stored as `timestamptz` in UTC. Services take a `Clock` so tests can control it.

## Testing

| Level | Tool | Covers | Runs against |
| --- | --- | --- | --- |
| Unit | Jest | Pure rules: permissions, workflow moves, proration, cursor encoding | Nothing external |
| Integration | Jest + Supertest | Modules through HTTP, tenancy, jobs | Real Postgres and Redis |
| Component | Jest + Testing Library | Forms, tables, error and empty states | jsdom, mocked network |
| End to end | Playwright | A short list of journeys that must never break | Production build of the full stack |

Postgres is never mocked. Tenant isolation, unique constraints and locking live in the database, and a mock
would test none of them. Each Jest worker gets its own database, cloned from a migrated template.

Every endpoint that returns or changes tenant data needs a test showing that a second organization cannot
reach it.

## Environments and delivery

- **Local:** `docker compose up` starts Postgres, Redis, API, worker and web, and runs migrations.
- **CI on every pull request:** lint, typecheck, unit, integration, build, Playwright, and a Compose smoke test
  from a clean checkout.
- **CI on a schedule:** full-volume seed (50 organizations, 5,000 users, 300,000 tickets) plus a check of the main
  queries' timings.

There is no hosted environment.

## Toolchain

Versions are pinned to releases that work together on Node 22, which is not always the newest release. The
[decisions log](decisions-log.md) has the reasons.

| Area | Choice |
| --- | --- |
| Runtime | Node 22 LTS, pnpm 9 workspaces |
| Language | TypeScript 5.9, `strict` |
| API | NestJS 11, Zod 4 |
| Data | PostgreSQL 18, Prisma 7 with the `pg` driver adapter |
| Jobs | Redis 7, BullMQ 6 |
| Web | React 19, Vite 8, React Router 7, TanStack Query 5 |
| Tests | Jest 30, Supertest, Testing Library, Playwright |

## Risks we accept for now

- **A tenant transaction holds a connection for its whole callback.** Slow work inside `TenantDb.run` can exhaust
  the pool. Network calls inside it are not allowed.
- **Full-text search cannot use its own index under row-level security.** It narrows by organization first.
  [ADR 6](adr/0006-search-in-postgres.md) sets the size at which we revisit this.
- **One database for everything.** A heavy tenant can slow down others. Rate limits and statement timeouts reduce
  the effect; they do not remove it.
