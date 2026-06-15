---
title: Constitution
area: root
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [method/principles.md]
summary: >
  The framework's own hard rules — the five operating principles as binding,
  non-compressible invariants plus authoring rules every agent must follow.
---

# Constitution

> Hard rules for this repository. Loaded by every agent. Never summarized away.
> The five principles below are mirrored verbatim from the canonical source,
> [method/principles.md](method/principles.md); change both together.

## The five operating principles (binding invariants)

1. **Progressive disclosure is the architecture.** Agents load ~100 tokens to
   know a document exists and what it covers, and load full bodies on demand.
   Every directory has a small `CLAUDE.md`; every manifest-eligible file has
   frontmatter; the root stays minimal.
2. **One topic per file, ~300 lines max.** Split monoliths along their seams.
3. **Single source of truth, no duplication.** A fact lives in exactly one file;
   everything else links. The sole sanctioned exception is the hard rules
   themselves (this constitution and `skill/SKILL.md` mirror
   `method/principles.md`).
4. **Decisions are immutable records; specs are living documents.** Locked
   decisions become append-only ADRs; specs evolve with version frontmatter and
   changelogs.
5. **Hard rules live in non-compressible places.** Project-wide invariants live
   in this short, stable file — loaded by every agent, never summarized away.

## Authoring rules

- Every `.md` file except `README.md` and per-directory `CLAUDE.md` carries the
  frontmatter schema in
  [conventions/frontmatter.md](conventions/frontmatter.md).
- Living docs append a dated `## Changelog` entry and bump `version`/`updated` on
  every meaningful change ([conventions/changelog.md](conventions/changelog.md)).
- Names follow [conventions/naming.md](conventions/naming.md).
- After editing docs, run `skill/scripts/validate_frontmatter.py`, then
  `skill/scripts/build_index.py` to regenerate `INDEX.md`.

## Process invariants

- **No code, scaffolding, or implementation skill until a design is approved** —
  for EVERY project, regardless of perceived simplicity.
- **The only skill invoked after brainstorming is `writing-plans`.**

## Changelog

- 2026-06-15 — Initial constitution.
