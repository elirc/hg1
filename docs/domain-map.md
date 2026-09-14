# Domain map

Status: proposed, 2026-09-16.

Each domain is a module in `apps/api/src/modules`, a set of tables, and an owner. Ownership is enforced through
`CODEOWNERS`. The people are described in [team.md](team.md).

## Dependencies

An arrow means "calls". Dashed arrows are events through the outbox.

```mermaid
flowchart TD
  web["Web app"] --> identity & orgs & projects & tickets & search & notifications & billing & admin
  publicapi["Public API"] --> tickets & projects & search
  admin["Admin + audit"] --> orgs & billing
  search["Search"] --> projects
  tickets["Tickets"] --> projects["Projects + workflows"]
  projects --> orgs["Organizations"]
  billing["Billing"] --> orgs
  orgs --> identity["Identity"]
  orgs -.->|"member.*"| billing
  tickets -.->|"ticket.*, comment.*"| notifications["Notifications"]
  orgs -.->|"invite.*"| notifications
  billing -.->|"subscription.*, invoice.*"| notifications
  identity & orgs & projects & tickets & billing -.->|"all events"| admin
```

There are no cycles in the solid arrows. A change that adds one needs an ADR.

Seat limits are the case to watch. Accepting an invite (Organizations) must check the seat count (Billing), and Billing
already depends on Organizations. So Organizations declares a `SeatPolicy` interface and Billing implements it. The
arrow keeps pointing from Billing to Organizations.

## Domains

### Identity
- **Owner:** Devon Okafor
- **Does:** sign-up, email verification, login, logout, sessions, password reset
- **Tables:** `users`, `sessions`, `user_tokens`
- **Exposes:** `getUser`, `getUsersByIds`, `SessionGuard`
- **Emits:** `user.registered`, `user.password_changed`
- **Does not know about** organizations. A user exists before joining one and may belong to several.

### Organizations
- **Owner:** Devon Okafor, with Marta Lindqvist for tenancy
- **Does:** organizations, memberships, roles, invites, organization switching
- **Tables:** `organizations`, `memberships`, `invites`
- **Exposes:** `OrgContextGuard`, `getMembership`, `listMembers`, `countBillableSeats`, and the `SeatPolicy` interface
- **Emits:** `org.created`, `member.joined`, `member.removed`, `member.role_changed`, `invite.created`
- **Invariant:** an organization always has at least one owner.

### Projects and workflows
- **Owner:** Priya Raman
- **Does:** projects, project access for guests, statuses, allowed transitions, labels
- **Tables:** `projects`, `project_members`, `workflow_statuses`, `workflow_transitions`, `labels`
- **Exposes:** `assertProjectAccess`, `getWorkflow`, `assertTransitionAllowed`, `allocateTicketNumber`
- **Emits:** `project.created`, `project.archived`, `workflow.changed`

### Tickets
- **Owner:** Priya Raman
- **Does:** tickets, assignment, comments, attachments, watchers, activity history
- **Tables:** `tickets`, `ticket_labels`, `ticket_watchers`, `comments`, `attachments`, `ticket_activity`
- **Exposes:** `createTicket`, `updateTicket`, `transitionTicket`, `getTicketByKey`
- **Emits:** `ticket.created`, `ticket.updated`, `ticket.assigned`, `ticket.status_changed`, `comment.created`
- **Invariant:** every change to a ticket writes its activity row in the same transaction.

### Search and filtering
- **Owner:** Tomas Herrera
- **Does:** ticket lists, filter language, text search, sorting, cursors, saved filters
- **Tables:** `saved_filters`; reads `tickets` through read-only queries
- **Exposes:** `searchTickets(filter, sort, cursor)`

### Notifications
- **Owner:** Hana Kobayashi
- **Does:** in-app notifications, mock email, per-user preferences
- **Tables:** `notifications`, `notification_preferences`, `email_messages`
- **Consumes:** ticket, comment, invite and billing events
- **Invariant:** one event produces at most one notification per person per channel.

### Billing
- **Owner:** Luke Brennan
- **Does:** plans, seats, subscriptions, invoices, provider webhooks
- **Tables:** `plans`, `subscriptions`, `invoices`, `billing_webhook_events`
- **Exposes:** `getEntitlements(orgId)`, and an implementation of `SeatPolicy`
- **Consumes:** `member.joined`, `member.removed`
- **Emits:** `subscription.updated`, `subscription.past_due`, `invoice.paid`

### Admin console and audit log
- **Owner:** Aisha Bello
- **Does:** organization settings, member administration, audit log and export, usage overview
- **Tables:** `audit_log`
- **Consumes:** every event, to write audit entries
- **Invariant:** audit rows are append-only. The application role has no `UPDATE` or `DELETE` on the table.

### Public API
- **Owner:** Noah Fischer
- **Does:** `/api/v1`, API keys, rate limits, OpenAPI document, deprecation headers
- **Tables:** `api_keys`
- **Rule:** maps to its own response types. It never returns an internal type directly.

### Platform
- **Owner:** Marta Lindqvist
- **Does:** monorepo, CI, Compose, `TenantDb`, configuration, errors, logging, feature flags, shared packages
- **Tables:** `feature_flags`, `feature_flag_overrides`, `outbox_events`
- **Exposes:** `TenantDb`, `Outbox.publish(tx, event)`, `isEnabled(flag, orgId)`
- **Note:** Hana Kobayashi owns the queue and outbox code inside Platform. It lives here because every domain writes to it.

### Web shell and design system
- **Owner:** Sofia Marin
- **Does:** routing, layout, API client, `packages/ui`, accessibility, Playwright
- **Note:** domain owners write their own screens. Sofia reviews them.

## Work that crosses domains

These need agreement between owners before code is written:

| Change | Owners | Why it needs coordination |
| --- | --- | --- |
| Seat limits on invite acceptance | Billing, Organizations | Two invites accepted at the same moment must not exceed the limit |
| Guest access | Organizations, Projects, Search, Public API | Every read path must respect project membership |
| Event payload versions | Notifications, Tickets, Admin | Producers and consumers deploy together, but queued jobs outlive a deploy |
| Ticket keys after a project rename | Projects, Tickets, Public API | Old links and API clients must keep working |
