---
title: Template — Design Doc
area: templates
status: stable
version: 1.1
updated: 2026-06-15
depends_on: [method/brainstorming.md, conventions/naming.md]
summary: >
  Copy-paste starter for the design doc produced by the Brainstorming method —
  saved to the project's spec location (default specs/YYYY-MM-DD-<topic>-design.md), section per concern.
---

# Template — Design Doc

Copy the block below to the project's spec location (default
`specs/YYYY-MM-DD-<topic>-design.md`; see
[conventions/naming.md](../conventions/naming.md)). This is the single artifact
[Brainstorming](../method/brainstorming.md) hands to the
[Librarian](../method/librarian.md). Present each section to the user and get
approval before writing.

````markdown
---
title: <Topic> — Design
area: specs
status: <draft|locked>
version: 1.0
updated: YYYY-MM-DD
summary: >
  One-to-two sentence summary for discovery.
---

# <Topic> — Design

## Goal

<What we're building and the success criteria.>

## Decisions (locked this session)

| Decision | Choice |
| -------- | ------ |
| <name>   | <choice> |

## Approaches considered

- **<Recommended>** — <trade-offs>.
- <Alternative> — <trade-offs>.

## Architecture

<Components, their responsibilities, and how they communicate.>

## Data flow

<How information moves through the system.>

## Error handling

<Failure modes and how they're handled.>

## Testing

<How each unit is validated independently.>

## Non-goals

- <Explicitly out of scope.>

## Changelog

- YYYY-MM-DD — Initial design.
````

## Changelog

- 2026-06-15 — Initial design-doc template.
- 2026-06-15 — Generalized the save path to the project's spec location
  (default `specs/`).
