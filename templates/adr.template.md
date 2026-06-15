---
title: Template — ADR
area: templates
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [method/principles.md, conventions/naming.md]
summary: >
  Copy-paste starter for an Architecture Decision Record — an immutable,
  append-only record of one locked decision, its context, and its consequences.
---

# Template — ADR

Copy the block below to `decisions/adr-NNNN-kebab-title.md` (see
[conventions/naming.md](../conventions/naming.md)). ADRs are **immutable**: once
accepted, do not edit the decision — supersede it with a new ADR that references
this one, and set this one's frontmatter `status: superseded`. In frontmatter,
an accepted ADR uses `status: locked` (the manifest lifecycle value for frozen
content); the ADR's own `Status:` line uses the domain word `accepted`.

````markdown
---
title: ADR-NNNN — <decision title>
area: decisions
status: <locked|superseded>
version: 1.0
updated: YYYY-MM-DD
summary: >
  One-to-two sentence summary of the decision for INDEX.md discovery.
---

# ADR-NNNN — <decision title>

- **Date:** YYYY-MM-DD
- **Status:** <accepted | superseded by ADR-MMMM>

## Context

<What forces led to this decision? What was being decided and why now?>

## Decision

<The decision, stated plainly in one or two sentences.>

## Consequences

<What becomes easier, harder, or constrained as a result. Trade-offs accepted.>

## Alternatives considered

- <Alternative A> — <why not>.
- <Alternative B> — <why not>.
````

## Changelog

- 2026-06-15 — Initial ADR template.
