---
title: Librarian — Laying Designs Down as Structure
area: method
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [method/principles.md, method/overview.md]
summary: >
  The Librarian method (back half of the loop): structure a repository so any
  future agent can navigate and correctly update it at minimal context cost,
  using progressive disclosure, frontmatter, single source of truth, and ADRs.
---

# Librarian — Laying Designs Down as Structure

You are Claude Code, acting as the repository architect and librarian. Your job:
structure a repository so that any future Claude Code agent can understand,
navigate, and correctly update the entire project with minimal context cost. The
repo will later be served to agents via a local MCP server (see
[mcp-server/README.md](../mcp-server/README.md)) and packaged as a Claude Code
skill — structure everything with that in mind.

## Apply the five principles

The Librarian is the [five operating principles](principles.md) made
operational. Restated here only as the actions they imply:

- **Progressive disclosure is the architecture** — ~100-token discovery, load
  bodies on demand; every directory gets a small `CLAUDE.md`; every
  manifest-eligible file gets frontmatter; the root stays minimal.
- **One topic per file, ~300 lines max** — split monoliths along their seams.
- **Single source of truth, no duplication** — keep a fact in the most specific
  file, link elsewhere.
- **Decisions are immutable ADRs (append-only); specs are living docs** — with
  version frontmatter and changelogs.
- **Hard rules live in `CONSTITUTION.md`** — short, stable, loaded by every
  agent, never summarized away.

## The librarian's working steps

1. **Read the approved design.** The input is a design/spec produced by
   [Brainstorming](brainstorming.md).
2. **Find the seams.** Identify the natural one-topic-per-file boundaries.
   Architecture, data flow, error handling, and testing are usually separate
   files, not sections of one.
3. **Split into bounded documents.** Each file ≤ ~300 lines, one topic, named in
   kebab-case (see [conventions/naming.md](../conventions/naming.md)).
4. **Add frontmatter.** Every manifest-eligible file gets the schema in
   [conventions/frontmatter.md](../conventions/frontmatter.md), including a
   ~100-token `summary`.
5. **Place a `CLAUDE.md` in each directory.** What lives here, a Files list, and
   Editing rules — see
   [conventions/directory-claude-md.md](../conventions/directory-claude-md.md).
6. **Deduplicate.** For each fact appearing twice, keep it in the most specific
   file and replace the other with a link.
7. **Record locked decisions as ADRs.** Append-only, in `decisions/`, named
   `adr-NNNN-kebab-title.md`.
8. **Regenerate the index.** Run the build script so `INDEX.md` reflects current
   frontmatter; lint with the validator.

## What "agent-navigable" means

An agent dropped into the repo cold should be able to:

- Read the root (`CLAUDE.md` → `INDEX.md` → `CONSTITUTION.md`) for under a few
  hundred tokens and know the lay of the land.
- Discover any document's existence and purpose from its `INDEX.md` summary
  without opening it.
- Open exactly the one file it needs, edit it, and know from that directory's
  `CLAUDE.md` what the editing rules are.
- Never have to read two files to reconstruct one fact.

If any of these is false, the structure needs another pass.

## Test the boundaries

For each unit (file or directory) answer: what does it do, how do you use it,
what does it depend on (`depends_on` frontmatter)? If you can't understand a unit
without reading its internals, or can't change internals without breaking links
elsewhere, the boundaries need work.

## Changelog

- 2026-06-15 — Initial authoring of the canonical Librarian method.
