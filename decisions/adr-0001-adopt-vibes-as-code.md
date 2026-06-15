---
title: ADR-0001 — Adopt Vibes as Code for this repository
area: decisions
status: locked
version: 1.0
updated: 2026-06-15
summary: >
  This repository documents the Vibes as Code method and is itself built using
  the method, applying the five operating principles as binding invariants.
---

# ADR-0001 — Adopt Vibes as Code for this repository

- **Date:** 2026-06-15
- **Status:** accepted

## Context

We are founding a brand-new, standalone, open-source framework — Vibes as Code —
in an empty repository. We must decide how the repository governs itself: by ad
hoc convention, or by the very method it documents.

## Decision

The repository both documents Vibes as Code and is built using it. The five
operating principles ([method/principles.md](../method/principles.md)) are
binding invariants for this repo, restated in
[CONSTITUTION.md](../CONSTITUTION.md). The scaffold itself was produced by running
the Brainstorming method (design doc at
`docs/superpowers/specs/2026-06-15-vibes-as-code-scaffold-design.md`).

## Consequences

- The repo is its own first worked example; structure and documentation cannot
  drift from the method without the method visibly failing.
- Every contributor must follow the conventions in
  [conventions/](../conventions/CLAUDE.md) and regenerate `INDEX.md` after edits.
- Slightly more authoring overhead per file (frontmatter, summaries) in exchange
  for cheap agent navigation.

## Alternatives considered

- **Plain docs repo with no self-governance** — simpler, but would undercut the
  framework's credibility and provide no dogfooding signal.
- **Method docs only, structure later** — rejected in favor of the full scaffold
  so the conventions are demonstrated, not just asserted.
