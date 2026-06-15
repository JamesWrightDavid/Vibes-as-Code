---
title: The Five Operating Principles
area: method
status: stable
version: 1.0
updated: 2026-06-15
summary: >
  The five non-negotiable principles that govern every Vibes as Code repository:
  progressive disclosure, one topic per file, single source of truth, immutable
  decisions vs living specs, and hard rules in non-compressible places.
---

# The Five Operating Principles

These are the backbone of the method. They are authored here once (canonical)
and mirrored — deliberately and in sync — into `CONSTITUTION.md` and
`skill/SKILL.md`, because hard rules must live in non-compressible places (see
Principle 5). Everywhere else, link here.

## 1. Progressive disclosure is the architecture

Agents should load ~100 tokens to learn that a document exists and what it
covers, and only load full bodies on demand. This shapes the whole repo:

- Every directory gets a small `CLAUDE.md` (what lives here, file list, editing
  rules).
- Every manifest-eligible file gets frontmatter with a one-to-two sentence
  `summary`.
- The root stays minimal so the first read is cheap.
- `INDEX.md` is the cheap discovery surface: the summaries, not the bodies.

## 2. One topic per file, ~300 lines max

Monoliths are hostile to agent context budgets. Split documents along their
natural seams so an agent can load exactly the topic it needs and nothing else.
If a file grows past ~300 lines, that is a signal it contains more than one
topic — split it.

## 3. Single source of truth, no duplication

A fact lives in exactly one file; everything else links to it. When the same
fact appears twice, keep it in the more specific file and replace the other
copy with a link. Duplication is the root cause of drift: two copies of a fact
become two different facts the moment one is edited.

The one sanctioned exception is the hard rules themselves (Principle 5), which
are intentionally mirrored into non-compressible homes and kept in sync.

## 4. Decisions are immutable records; specs are living documents

- **Decisions** that lock a direction become ADRs (Architecture Decision
  Records). ADRs are append-only: you do not edit a past decision, you supersede
  it with a new one that references it.
- **Specs** evolve. They carry `version` and `updated` frontmatter and an
  append-only `## Changelog` narrating how they changed.

Knowing which kind of document you are editing tells you whether to overwrite
(spec) or append (decision).

## 5. Hard rules live in non-compressible places

Project-wide invariants belong in a short, stable `CONSTITUTION.md` that every
agent loads and that is never summarized away. If a rule can be paraphrased out
of existence under context pressure, it is not yet a hard rule. Keep the
constitution short enough that it is always worth loading in full.

## Changelog

- 2026-06-15 — Initial authoring of the five principles as the canonical source.
