# Team

Fictional. Each engineer is a simulated persona with an owned area. `CODEOWNERS` uses their `trackwise.example`
addresses, which do not belong to real GitHub accounts.

| Engineer | Level | Owns | Tends to care about in review |
| --- | --- | --- | --- |
| Marta Lindqvist | Staff | Platform, tenancy, CI | Boundaries, failure modes, migration safety |
| Devon Okafor | Senior | Identity, organizations | Security, session handling, authorization |
| Priya Raman | Senior | Projects, workflows, tickets | Domain rules, transactions, naming |
| Luke Brennan | Senior | Billing | Idempotency, money, concurrency |
| Sofia Marin | Senior | Web shell, design system, Playwright | Accessibility, loading and error states |
| Tomas Herrera | Mid | Search and filtering | Query plans, indexes |
| Hana Kobayashi | Mid | Notifications, queue, outbox | Retries, duplicates, observability |
| Aisha Bello | Mid | Admin console, audit log | Traceability, permissions |
| Noah Fischer | Mid | Public API | Contracts, backwards compatibility |

## Review rules

- The reviewer is never the author. The owner of every touched domain reviews.
- Changes to tenancy, migrations or authorization also need Marta or Devon.
- Every comment is resolved with a change or a reason before merge.
