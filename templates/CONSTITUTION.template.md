---
title: Template — CONSTITUTION.md
area: templates
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [method/principles.md]
summary: >
  Copy-paste starter for a project's CONSTITUTION.md — the short, stable,
  non-compressible home of project-wide hard rules, loaded by every agent.
---

# Template — CONSTITUTION.md

Copy the block below to `CONSTITUTION.md` at your repo root. Keep it short enough
that it is always worth loading in full. The five operating principles are
mirrored verbatim (canonical source:
[method/principles.md](../method/principles.md)); add your own project
invariants beneath them.

````markdown
# Constitution

> Hard rules. Loaded by every agent. Never summarized away. Append-only in
> spirit: amend deliberately, record the amendment in the changelog.

## The five operating principles

1. **Progressive disclosure is the architecture.** ~100-token discovery; load
   bodies on demand; every directory has a small CLAUDE.md; every
   manifest-eligible file has frontmatter; the root stays minimal.
2. **One topic per file, ~300 lines max.** Split monoliths along their seams.
3. **Single source of truth, no duplication.** A fact lives in one file;
   everything else links.
4. **Decisions are immutable ADRs (append-only); specs are living documents**
   (versioned, with changelogs).
5. **Hard rules live in non-compressible places** — this file.

## Project invariants

- <invariant 1 — e.g. "All public APIs are versioned.">
- <invariant 2>

## Authoring rules

- Frontmatter is required on every manifest-eligible `.md` (see
  conventions/frontmatter.md).
- No code/scaffolding/implementation until a design is approved.
- The only skill invoked after brainstorming is `writing-plans`.

## Changelog

- YYYY-MM-DD — <amendment>.
````

## Changelog

- 2026-06-15 — Initial constitution template.
