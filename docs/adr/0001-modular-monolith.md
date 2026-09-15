# ADR 1: One codebase, one application, strict module boundaries

- **Status:** Proposed, 2026-09-14
- **Deciders:** Marta Lindqvist, Devon Okafor, Priya Raman, Luke Brennan

## Context

Nine engineers will work on ten domains at once. Many features cross domains: accepting an invite touches
organizations, billing and notifications, and must be consistent.

## Decision

Build one NestJS application in a pnpm monorepo, with one module per domain. It has two entry points, HTTP and
worker, that ship together. ESLint forbids importing another module except through its `index.ts`, and forbids
cycles. A module does not query another module's tables, apart from read-only reporting queries in Admin and
Search.

## Alternatives

- **A service per domain.** Teams could deploy alone, but creating a ticket would span several databases. We have
  no scaling or organizational problem that pays for that.
- **One application without enforced boundaries.** Fastest at first. By month six every module reads every table,
  and no owner can change their schema safely.

## Consequences

- Work across domains can share a transaction, and a refactor can land in one pull request.
- A bad deploy affects every domain, and one module's memory leak is everyone's problem.
- Boundaries rely on lint and review. Someone will want an exception; the answer is a facade method.

## Revisit when

One domain needs a very different scaling profile, or deploys regularly wait on another team.
