---
title: Template — Spec
area: templates
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [conventions/frontmatter.md, conventions/changelog.md]
summary: >
  Copy-paste starter for a living feature spec — versioned, with a changelog —
  capturing purpose, requirements, design, and acceptance criteria.
---

# Template — Spec

Copy the block below to your spec's location. A spec is a **living document**:
bump `version`/`updated` and append to `## Changelog` on every meaningful change.

````markdown
---
title: <Feature> Spec
area: specs
status: <draft|stable|locked>
version: 1.0
updated: YYYY-MM-DD
depends_on: [<related design doc or specs>]
summary: >
  One-to-two sentence summary for INDEX.md discovery.
---

# <Feature> Spec

## Purpose

<What problem does this solve, for whom, and why now?>

## Requirements

- <Requirement 1>
- <Requirement 2>

## Non-goals

- <Explicitly out of scope.>

## Design

<How it works. Link to a design doc for the long form; keep this focused.>

## Acceptance criteria

- [ ] <Observable, testable condition 1>
- [ ] <Observable, testable condition 2>

## Open questions

- <Anything unresolved. Empty before status: stable.>

## Changelog

- YYYY-MM-DD — Initial spec.
````

## Changelog

- 2026-06-15 — Initial spec template.
