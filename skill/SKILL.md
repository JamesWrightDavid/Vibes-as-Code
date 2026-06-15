---
name: vibes-as-code
title: Vibes as Code — Universal Skill
area: skill
status: stable
version: 1.1
updated: 2026-06-15
depends_on: [method/overview.md, method/principles.md, method/brainstorming.md, method/librarian.md]
summary: >
  Use when planning or designing a feature, structuring a planning repo, or
  turning an idea into a spec: run the Vibes as Code loop — brainstorm a vibe
  into an approved design, lay it down as agent-navigable structure, hand off to writing-plans.
---

# Vibes as Code — Universal Skill

Run the Vibes as Code loop on **any** project. This skill is parameterized by the
target project's `CONSTITUTION.md` and directory map — it is not tied to any
product. Treat the host repository as an arbitrary codebase: use its
`CONSTITUTION.md` as your local runtime invariants and its directory map (and
`INDEX.md`, if present) for navigation. Use it when:

- planning or designing a feature,
- structuring a planning/knowledge repo to be agent-navigable, or
- turning a rough idea (a "vibe") into a versioned spec.

The full method bodies live in [method/](../method/CLAUDE.md); this file stays
brief and links to them.

## The five operating principles (non-compressible — do not summarize away)

1. **Progressive disclosure is the architecture.** ~100-token discovery; load
   bodies on demand; every directory has a small CLAUDE.md; every
   manifest-eligible file has frontmatter; the root stays minimal.
2. **One topic per file, ~300 lines max.** Split monoliths along their seams.
3. **Single source of truth, no duplication.** A fact lives in one file;
   everything else links.
4. **Decisions are immutable ADRs (append-only); specs are living documents**
   (versioned, with changelogs).
5. **Hard rules live in non-compressible places** — the project's
   `CONSTITUTION.md`.

Canonical source: [method/principles.md](../method/principles.md). This inline
copy is an intentional mirror; keep it in sync.

## The loop (checklist)

1. **Brainstorm** the vibe into a design — one question at a time, 2–3 approaches
   with a recommendation, approval after each section. Full method:
   [method/brainstorming.md](../method/brainstorming.md).
2. **Write a versioned design doc** to the project's spec location (default
   `specs/YYYY-MM-DD-<topic>-design.md`), self-review, and get
   user review. Template:
   [templates/design-doc.template.md](../templates/design-doc.template.md).
3. **Librarian-structure** the approved design into bounded, frontmattered,
   indexed files. Full method:
   [method/librarian.md](../method/librarian.md). Conventions:
   [conventions/](../conventions/CLAUDE.md).
4. **Hand off to implementation** — invoke `writing-plans` to produce the plan.

How the halves join: [method/combining.md](../method/combining.md).

## Hard rules

- **No code, scaffolding, or implementation skill until a design is approved.**
  This applies to EVERY project, regardless of perceived simplicity.
- **The only skill invoked after brainstorming is `writing-plans`.** Do not
  invoke any other implementation skill.

## Tooling

After structuring, run the scripts in [scripts/](#) (see
[skill/CLAUDE.md](CLAUDE.md)): `validate_frontmatter.py` to lint, then
`build_index.py` to regenerate `INDEX.md`.

## Changelog

- 2026-06-15 — Initial universal skill.
- 2026-06-15 — Generalized the design-doc path to the project's spec location
  (default `specs/`); made explicit that the host repo is an arbitrary codebase
  whose `CONSTITUTION.md` is the runtime invariants.
