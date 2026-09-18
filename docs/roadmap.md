# Roadmap

Six two-week sprints after a foundation sprint. Each owner ships small pull requests, normally under 400 changed lines
without lockfiles and generated code. We expect 45 to 55 merged pull requests in total.

| Sprint | Dates (2026) | Goal | Main work |
| --- | --- | --- | --- |
| 0 | 14 – 25 Sep | Anyone can run the project | Plan, monorepo, Compose, CI, `TenantDb`, base schema, shared packages |
| 1 | 28 Sep – 9 Oct | A person can sign up and create a project | Sign-up, login, sessions, organizations, projects, app shell |
| 2 | 12 – 23 Oct | A team can track work | Invites, roles, workflows, tickets, comments, ticket page |
| 3 | 26 Oct – 6 Nov | Work is easy to find | Filters, text search, saved filters, board, labels, outbox and queue |
| 4 | 9 – 20 Nov | Trackwise tells you what changed, and can charge | In-app and email notifications, plans, checkout, webhooks, attachments |
| 5 | 23 Nov – 4 Dec | Admins and integrators are served | Audit log, admin console, API keys, `/api/v1`, rate limits, seat limits |
| 6 | 7 – 18 Dec | It holds up under load | Full-volume seed, performance work, guest access everywhere, bulk actions, hardening |

## Cross-domain work

| Sprint | Change | Owners |
| --- | --- | --- |
| 3 | Domain events through the outbox | Hana, Priya, Devon |
| 5 | Seat limits when an invite is accepted | Luke, Devon |
| 5 | Every sensitive action reaches the audit log | Aisha and all owners |
| 6 | Guests see only their projects in lists, search and the public API | Devon, Priya, Tomas, Noah |

## Done, for every sprint

- `docker compose up` works from a clean checkout, including migrations and a small seed.
- Lint, typecheck, tests and build pass in CI on `main`.
- The docs match what was built, and anything cut is in the [decisions log](decisions-log.md).
