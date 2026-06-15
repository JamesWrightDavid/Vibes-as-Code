---
title: Frontmatter Schema
area: conventions
status: stable
version: 1.0
updated: 2026-06-15
summary: >
  The YAML frontmatter schema every manifest-eligible Markdown file must carry —
  required fields, the area/status enums, and how the ~100-token summary powers
  progressive disclosure.
---

# Frontmatter Schema

Every `.md` file **except** `README.md` and per-directory `CLAUDE.md` (both
excluded from the manifest) starts with YAML frontmatter. The frontmatter is the
~100-token discovery surface that powers progressive disclosure
([principles.md](../method/principles.md), Principle 1).

## The schema

```yaml
---
title: Human-readable title
area: <method|conventions|templates|skill|decisions|root|examples|specs>
status: <stable|draft|locked|superseded>
version: <semantic, e.g. 1.0>
updated: <YYYY-MM-DD>
depends_on: [optional list of files to read first]
summary: >
  One-to-two sentence summary used for ~100-token discovery in INDEX.md.
---
```

## Fields

| Field        | Required | Notes |
| ------------ | -------- | ----- |
| `title`      | yes      | Human-readable; shown in `INDEX.md`. |
| `area`       | yes      | Must be one of the enum values below. |
| `status`     | yes      | Must be one of the enum values below. |
| `version`    | yes      | Semantic-ish, e.g. `1.0`, `1.1`, `2.0`. |
| `updated`    | yes      | ISO date `YYYY-MM-DD` of last meaningful change. |
| `depends_on` | no       | List of repo-relative paths to read first. |
| `summary`    | yes      | One to two sentences; the discovery text. Keep it ~100 tokens. |

## `area` enum

`method` · `conventions` · `templates` · `skill` · `decisions` · `root` ·
`examples` · `specs`

- `root` — top-level docs like `CONSTITUTION.md`, `GLOSSARY.md`.
- `specs` — design/spec/process artifacts (e.g. the example's design and spec).

## `status` enum

- `draft` — in progress, not yet trustworthy.
- `stable` — current and reliable (living docs).
- `locked` — frozen content (e.g. an accepted ADR, a finalized spec).
- `superseded` — replaced; should link to its successor.

## Validation

`skill/scripts/validate_frontmatter.py` enforces this schema: required fields
present, `area`/`status` within enums, `updated` an ISO date. It exits non-zero
on any violation so it can gate CI. See
[skill/CLAUDE.md](../skill/CLAUDE.md).

## Changelog

- 2026-06-15 — Initial schema; added `specs` to the `area` enum to cover
  design/spec artifacts.
