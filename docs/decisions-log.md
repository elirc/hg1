# Decisions log

Smaller calls, newest last. Large ones are in the [ADRs](adr/README.md).

| Date | Decision | Why |
| --- | --- | --- |
| 2026-09-14 | NestJS 11, not 12 | Version 12 ships only as ES modules, and we do not want to depend on Jest's ES module support |
| 2026-09-14 | TypeScript 5.9, not 7 | `ts-jest` accepts versions below 7, and `typescript-eslint` below 6.1 |
| 2026-09-14 | Prisma 7, not 8 | The Prisma 8 CLI needs Node 22.18 or newer, and `@prisma/client` 8 is not the published default yet |
| 2026-09-14 | React Router 7, not 8 | Version 8 needs Node 22.22 or newer |
| 2026-09-14 | API and worker are one app with two entry points | They share every module; two apps would only add wiring |
| 2026-09-15 | Code owners are listed by email address | Handles for fictional people could notify real GitHub users |
| 2026-09-15 | Pull requests are merged locally with a merge commit and pushed | Keeps the simulated sprint dates. GitHub then marks the pull request as merged |
| 2026-09-15 | Reviews are comments, not GitHub approvals | Every persona posts through one GitHub account, and GitHub does not let an author approve their own pull request |
| 2026-09-16 | `users`, `sessions` and five other tables have no `org_id` | They exist outside any organization. The full list and reasons are in the data model |
| 2026-09-16 | No text-search index | Row-level security prevents Postgres from using it. Measured in ADR 6 |
