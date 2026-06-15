---
title: Template — directory CLAUDE.md
area: templates
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [conventions/directory-claude-md.md]
summary: >
  Copy-paste starter for a per-directory CLAUDE.md — one-line purpose, a Files
  list, and Editing rules. No frontmatter (it is not indexed).
---

# Template — directory CLAUDE.md

Copy the block below to `<dir>/CLAUDE.md`. Keep it tiny (~25 lines). Per-directory
CLAUDE.md files carry **no frontmatter** — they are excluded from the manifest.
See [conventions/directory-claude-md.md](../conventions/directory-claude-md.md).

````markdown
# <dir>/

<One sentence: what lives here and why.>

## Files

- `<file-a>.md` — <short gloss>.
- `<file-b>.md` — <short gloss>.

## Editing rules

- <Living or immutable? What must stay in sync?>
- <What to run after editing, e.g. regenerate INDEX.md.>
````

## Changelog

- 2026-06-15 — Initial directory CLAUDE.md template.
