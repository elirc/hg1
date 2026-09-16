# ADR 6: Search and lists stay in Postgres, with keyset pagination

- **Status:** Proposed, 2026-09-16
- **Deciders:** Tomas Herrera, Marta Lindqvist, Priya Raman

## Context

Users filter tickets by project, status, assignee, label, dates and text, sort the result, and save the filter. We
plan for 300,000 tickets in total, with roughly 45,000 in the largest organization.

## Decision

- **Engine:** Postgres. `tickets.search_vector` is a generated column over title and description, title weighted higher.
- **Filters:** a small JSON structure, validated by Zod and shared by the API, the web app and `saved_filters`. It is
  compiled to parameterised SQL in one place. Only listed fields can be filtered or sorted.
- **Pagination:** keyset. The cursor encodes the last row's sort value and id, and is bound to the filter it came from.
  Every sort ends with `id`, so the order is total. Page size is 50 by default and 100 at most.
- **Totals:** exact up to 1,000, then shown as "1,000+". Counting every match on every page is the expensive part of
  most list screens.

## What we measured

Row-level security stops Postgres from using a text index ([ADR 2](0002-tenant-isolation-with-row-level-security.md)).
It finds the organization's tickets first and tests each for the text. For a term with no matches in an organization
of 8,520 tickets:

| Query | Rows examined | Time |
| --- | --- | --- |
| Under row-level security | 8,520 | 9.8 ms |
| Same search without a policy, using the text index | 60 | 0.4 ms |

This was one run on a developer laptop with short titles. Treat it as a comparison, not a benchmark. The cost grows with
the size of one organization, not with the whole table. We expect tens of milliseconds for our largest tenant, and the
scheduled full-volume job will tell us.

We therefore **do not create the text index**. It would slow down writes and never be read.

## Alternatives

- **Elasticsearch or OpenSearch.** Better relevance and scale. It adds a service to run, an indexing pipeline that can
  lag, and a second place where tenant isolation has to be right.
- **Offset pagination.** Simple, and allows jumping to page 40. Deep pages get slower, and rows are skipped or repeated
  when tickets change between requests.
- **A `SECURITY DEFINER` function for text search.** Gets the index back by stepping around the policy. It is our first
  option if search becomes slow, with its own review and tests, because it puts isolation back into hand-written SQL.

## Consequences

- No "go to page N", only next and previous.
- New tickets are searchable as soon as they are committed.
- Each supported sort needs an index that matches it. Adding a sort is a schema decision.
- Text ranking is basic, with no typo tolerance.

## Revisit when

Search takes longer than 300 ms at the 95th percentile for any tenant, or a single tenant passes 200,000 tickets.
