---
title: What a Per-Directory CLAUDE.md Must Contain
area: conventions
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [method/principles.md]
summary: >
  The required, deliberately tiny contents of every directory's CLAUDE.md — a
  one-line "what lives here", a Files list, and Editing rules — so agents orient
  without loading bodies.
---

# What a Per-Directory CLAUDE.md Must Contain

Every directory gets a `CLAUDE.md`. It is the local map an agent reads on entry.
Keep it tiny — it is read often and must stay cheap. It is excluded from the
manifest and therefore carries **no frontmatter**.

## Required sections

1. **A one-line "what lives here."** First line, a heading naming the directory
   and one sentence of purpose.
2. **A `## Files` list.** One bullet per file (and immediate subdir), each with a
   short gloss. This is the directory's discovery surface.
3. **`## Editing rules`.** The local rules: what must stay in sync, whether docs
   here are living or immutable, what to run after editing.

## Template

See [templates/directory-CLAUDE.template.md](../templates/directory-CLAUDE.template.md)
for a copy-paste starter.

## Rules

- Keep it short — ideally under ~25 lines. If it grows, the directory may be
  doing too much.
- No frontmatter (it is not indexed).
- Do not restate file bodies or the method; link to
  [method/](../method/CLAUDE.md) instead.
- Update the `## Files` list whenever you add or remove a file in the directory.
- A `CLAUDE.md` for a directory whose only job is to hold one kind of artifact
  (e.g. `scripts/`) may be folded into its parent's `CLAUDE.md` to avoid
  proliferation — note where it lives.

## Changelog

- 2026-06-15 — Initial per-directory CLAUDE.md convention.
