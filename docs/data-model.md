# Data model

Status: proposed, 2026-09-16. The Prisma schema in `packages/db` becomes the source of truth once it exists.

## Conventions

- **Names:** tables are plural `snake_case`; Prisma models are singular `PascalCase`, mapped with `@@map`.
- **Keys:** `uuid`, version 7, so new rows land next to each other in the index.
- **Tenant column:** every tenant table has `org_id uuid not null`.
- **Tenant foreign keys:** a tenant table refers to another with `(org_id, x_id)`, not `x_id` alone. A ticket cannot
  point at another organization's project, even if application code is wrong. Row-level security does not cover
  this: foreign key checks bypass it. Each parent table needs a unique `(org_id, id)` to support it.
- **Time:** `created_at` and `updated_at` are `timestamptz`.
- **Deletion:** tickets, comments and projects are archived or soft-deleted. Link tables are deleted for real.
- **Money:** integer minor units plus a currency code. Never floating point.

## Which tables are tenant-scoped

Everything except the tables below. Each exception has a reason, and a test fails if a new table is neither
scoped nor listed here.

| Table | Why it has no `org_id` |
| --- | --- |
| `organizations` | It is the tenant. Its policy compares `id` instead |
| `users`, `sessions`, `user_tokens` | People exist before, and independently of, an organization |
| `plans`, `feature_flags` | One catalogue for all customers |
| `billing_webhook_events` | A webhook is stored before we know which organization it belongs to |

`plans` and `feature_flags` are readable by the application role. The people tables and the webhook inbox are reachable
only through `SystemDb`, a second connection role that a short list of modules may import.

## Entities

```mermaid
erDiagram
  users ||--o{ sessions : has
  users ||--o{ memberships : "belongs through"
  organizations ||--o{ memberships : has
  organizations ||--o{ invites : sends
  organizations ||--o{ projects : owns
  organizations ||--|| subscriptions : has
  plans ||--o{ subscriptions : prices
  subscriptions ||--o{ invoices : bills
  organizations ||--o{ api_keys : issues
  organizations ||--o{ audit_log : records

  projects ||--o{ workflow_statuses : defines
  workflow_statuses ||--o{ workflow_transitions : "allows from"
  projects ||--o{ project_members : "grants guests"
  projects ||--o{ labels : has
  projects ||--o{ tickets : contains

  workflow_statuses ||--o{ tickets : "current status"
  memberships ||--o{ tickets : "assigned to"
  tickets ||--o{ comments : has
  tickets ||--o{ attachments : has
  tickets ||--o{ ticket_activity : logs
  tickets ||--o{ ticket_labels : tagged
  labels ||--o{ ticket_labels : tags
  tickets ||--o{ ticket_watchers : "watched by"

  memberships ||--o{ notifications : receives
  memberships ||--o{ saved_filters : saves
```

## Main tables

Only columns that carry a decision are listed.

### Identity and organizations

| Table | Columns worth knowing | Constraints |
| --- | --- | --- |
| `users` | `email` (stored lower-case), `password_hash` (argon2id), `email_verified_at` | unique `email` |
| `sessions` | `token_hash`, `expires_at`, `last_seen_at`, `revoked_at` | unique `token_hash`; the raw token is only in the cookie |
| `user_tokens` | `purpose` (verify, reset), `token_hash`, `expires_at`, `used_at` | unique `token_hash` |
| `organizations` | `slug`, `name` | unique `slug` |
| `memberships` | `user_id`, `role`, `status` (active, suspended) | unique `(org_id, user_id)` |
| `invites` | `email`, `role`, `token_hash`, `expires_at`, `accepted_at` | one open invite per `(org_id, email)`, partial unique index |

### Projects and workflows

| Table | Columns worth knowing | Constraints |
| --- | --- | --- |
| `projects` | `key` (such as `WEB`), `next_ticket_number`, `archived_at` | unique `(org_id, key)` |
| `workflow_statuses` | `name`, `category` (todo, in_progress, done), `position` | unique `(project_id, name)` |
| `workflow_transitions` | `from_status_id`, `to_status_id` | unique pair |
| `labels` | `name`, `color` | unique `(project_id, name)` |

Reports use `category`, not the status name, because each project chooses its own names.

### Tickets

| Table | Columns worth knowing | Constraints |
| --- | --- | --- |
| `tickets` | `number`, `title`, `description`, `type`, `priority`, `status_id`, `assignee_id`, `reporter_id`, `due_on`, `version`, `search_vector` (generated), `deleted_at` | unique `(project_id, number)` |
| `comments` | `author_id`, `body`, `edited_at`, `deleted_at` | |
| `attachments` | `storage_key`, `file_name`, `content_type`, `size_bytes` | unique `storage_key` |
| `ticket_activity` | `actor_id`, `kind`, `changes` (jsonb: field, from, to) | append-only |

- **Numbers.** `WEB-142` is the project key plus `number`. The number comes from
  `UPDATE projects SET next_ticket_number = next_ticket_number + 1 … RETURNING`, inside the transaction that
  inserts the ticket. Creation is therefore serialized per project, which we accept: no project creates tickets
  fast enough for it to matter.
- **Lost updates.** `version` goes up on every write. An update carries the version it read; no match returns 409.

### Notifications, billing, platform

| Table | Columns worth knowing | Constraints |
| --- | --- | --- |
| `outbox_events` | `type`, `payload`, `schema_version`, `published_at`, `attempts` | partial index on unpublished rows |
| `notifications` | `recipient_id`, `event_id`, `kind`, `read_at` | unique `(event_id, recipient_id)` |
| `email_messages` | `to_address`, `template`, `event_id`, `sent_at` | unique `(event_id, to_address, template)` |
| `subscriptions` | `plan_id`, `status`, `seats`, `provider_subscription_id`, `current_period_end` | unique `org_id` |
| `invoices` | `amount_cents`, `currency`, `status`, `provider_invoice_id` | unique `provider_invoice_id` |
| `billing_webhook_events` | `provider_event_id`, `payload`, `received_at`, `processed_at` | unique `provider_event_id` |
| `api_keys` | `prefix`, `key_hash`, `scopes`, `last_used_at`, `revoked_at` | unique `key_hash` |
| `audit_log` | `actor_id`, `action`, `target_type`, `target_id`, `metadata`, `ip` | append-only |

## How the main reads are served

| Read | Path |
| --- | --- |
| Ticket list, newest change first | `(org_id, project_id, updated_at desc, id desc)`, keyset cursor |
| My open tickets | `(org_id, assignee_id, updated_at desc, id desc)` where not deleted |
| Board column | `(org_id, project_id, status_id, updated_at desc, id desc)` |
| Ticket by key | unique `(org_id, key)` on projects, then unique `(project_id, number)` |
| Unread notifications | `(org_id, recipient_id, created_at desc)` where `read_at is null` |
| Audit log | `(org_id, created_at desc, id desc)` |

## Expected volume

The seed targets a mid-size deployment. Sizes are estimates until we measure them.

| Table | Rows | Note |
| --- | --- | --- |
| `organizations` | 50 | Skewed: the largest holds roughly 15% of all tickets |
| `users` | 5,000 | Some belong to more than one organization |
| `tickets` | 300,000 | |
| `comments` | about 900,000 | Long tail: most tickets have 0 to 3, a few have hundreds |
| `ticket_activity` | about 1,500,000 | The largest table |

Even data hides performance problems, so the skew is deliberate.

## Migrations

- Additive first: add, backfill, switch reads, then remove in a later release.
- One logical change per migration, reviewed as SQL and not only as a Prisma schema diff.
- Backfills on large tables run in batches as jobs, outside the migration.
- Applied migrations are never edited.
