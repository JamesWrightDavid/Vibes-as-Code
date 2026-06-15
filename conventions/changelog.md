---
title: Changelog Format
area: conventions
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [conventions/frontmatter.md]
summary: >
  How to record change history in living documents — an append-only ## Changelog
  section with dated, narrative entries — and how it differs from immutable ADRs.
---

# Changelog Format

Living documents (anything with `status: stable` or `draft`) carry an
append-only `## Changelog` section at the end. It is the human-readable history
that the `version`/`updated` frontmatter fields summarize.

## Format

```markdown
## Changelog

- YYYY-MM-DD — narrative of the change.
- YYYY-MM-DD — narrative of an earlier change.
```

- Newest entry first or last is fine, but be consistent within a file (this repo
  uses oldest-first, appending new entries at the bottom).
- Each entry is a date and a short narrative — *what changed and why*, not a
  diff.
- Append only. Do not rewrite past entries; they are the record.

## When to add an entry

Add an entry whenever you make a meaningful change to the document's content. In
the same edit:

1. Append the changelog line.
2. Bump `version` in the frontmatter (minor for additions/edits, major for
   rewrites or breaking restructure).
3. Set `updated` to today.

## Changelog vs ADR

A `## Changelog` tracks how a *living document* evolved. An **ADR** records an
*immutable decision* (see [decisions/CLAUDE.md](../decisions/CLAUDE.md) and the
[ADR template](../templates/adr.template.md)). If a change reverses a locked
decision, you do not edit the ADR — you write a new ADR that supersedes it, and
note the change in the affected specs' changelogs.

## Changelog

- 2026-06-15 — Initial changelog-format convention.
