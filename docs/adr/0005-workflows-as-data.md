# ADR 5: Workflows are per-project data, with append-only ticket history

- **Status:** Accepted, 2026-09-18
- **Deciders:** Priya Raman, Tomas Herrera, Noah Fischer

## Context

Teams want their own statuses. Reports and the public API need something stable to count. People also need to
trust the answer to "who changed this, and when".

## Decision

- Each project owns its `workflow_statuses` and the `workflow_transitions` allowed between them. New projects copy
  a default set.
- Every status has a fixed `category`: `todo`, `in_progress` or `done`. Code and reports depend on the category,
  never on a name.
- One function, `assertTransitionAllowed`, decides whether a move is legal. The board, the internal API and the
  public API all go through it.
- Every ticket change writes a `ticket_activity` row in the same transaction. Rows are never updated.
- Updates carry the `version` they read. A mismatch returns 409 and the client reloads.

## Alternatives

- **A fixed enum of statuses.** Simple and fast, and the first request from any real customer would be to change it.
- **A general workflow engine with conditions and hooks.** Powerful and hard to explain to users. Transitions can
  gain conditions later without changing this model.
- **Event sourcing, with tickets derived from history.** Perfect history, but every list needs a projection. We
  want the history, not the rebuild.
- **Last write wins.** Loses edits silently when two people have a ticket open.

## Consequences

- Deleting a status needs a replacement for the tickets that use it.
- `ticket_activity` becomes the largest table and will need partitioning or archiving first.
- Clients must handle 409. The web app shows what changed and lets the user apply their edit again.

## Revisit when

Customers ask for conditions or required fields on transitions, or `ticket_activity` passes 50 million rows.
