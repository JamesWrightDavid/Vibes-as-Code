---
title: Naming Rules
area: conventions
status: stable
version: 1.1
updated: 2026-06-15
summary: >
  File and directory naming rules for a Vibes as Code repo — kebab-case
  filenames, adr-NNNN-kebab-title.md for decisions, and YYYY-MM-DD-<topic>-design.md
  for design docs and specs.
---

# Naming Rules

Consistent names let an agent guess a path before reading the index. Keep them
predictable.

## Files

- **kebab-case** for filenames: `frontmatter.md`, `directory-claude-md.md`.
- No date prefix on ordinary docs.
- One topic per file; the name should say the topic.

## Directories

- **kebab-case**, lowercase, plural where it names a collection (`templates/`,
  `conventions/`, `decisions/`, `examples/`).
- Every directory contains a `CLAUDE.md`.

## ADRs (immutable decisions)

```
decisions/adr-NNNN-kebab-title.md
```

- `NNNN` is a zero-padded sequence number (`0001`, `0002`, …), never reused.
- The title is a short kebab-case slug of the decision.
- Example: `decisions/adr-0002-mit-license-and-design-only-mcp.md`.

## Design docs and specs

The one place a date prefix is used:

```
specs/YYYY-MM-DD-<topic>-design.md
```

- This path is the project's spec location. The default is a root-level `specs/`;
  the host repo's `CONSTITUTION.md` or conventions may override it.
- `YYYY-MM-DD` is the date the design was written.
- `<topic>` is a short kebab-case slug.
- Specs that live inside a worked example follow the same date-prefixed pattern
  for their design doc; their evolving spec body may simply be `spec.md`.

## Special files (fixed names)

These names are fixed and not kebab-case, by convention:

- `README.md`, `CLAUDE.md`, `CONSTITUTION.md`, `INDEX.md`, `GLOSSARY.md`,
  `LICENSE`, `SKILL.md`.
- Templates: `<thing>.template.md` (e.g. `adr.template.md`,
  `spec.template.md`).

## Changelog

- 2026-06-15 — Initial naming rules.
- 2026-06-15 — Generalized the design-doc path to the project's spec location
  (default `specs/`), replacing the Superpowers-specific `docs/superpowers/specs/`.
