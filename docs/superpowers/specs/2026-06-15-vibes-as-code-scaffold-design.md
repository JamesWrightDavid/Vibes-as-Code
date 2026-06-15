---
title: Vibes as Code — Scaffold Design
area: specs
status: locked
version: 1.0
updated: 2026-06-15
summary: >
  Design for scaffolding the standalone Vibes as Code framework repository:
  method docs, conventions, templates, a universal skill with build/validate
  tooling, an MCP server design stub, and a worked example.
---

# Vibes as Code — Scaffold Design

This is the design artifact produced by running the Brainstorming method on the
task of scaffolding the framework itself. It lives outside the curated manifest
(`docs/superpowers/specs/`, the location prescribed by the Brainstorming method)
because it is a process record, not framework content.

## Goal

Stand up a brand-new, standalone, open-source framework — **Vibes as Code** — as
an agent-navigable repository. The repo both *documents* the method and is
*built using* the method, so it is its own first worked example.

## Decisions (locked this session)

| Decision        | Choice                                                            |
| --------------- | ---------------------------------------------------------------- |
| Scope           | Full scaffold (all of Part 5) in one pass.                       |
| License         | MIT.                                                             |
| README framing  | Method-first.                                                    |
| MCP server      | Design only (`mcp-server/README.md`); no runnable code.         |
| Worked example  | A todo-list CLI (the canonical "too simple to need a design").  |
| Decisions dir   | Add `decisions/` with ADRs recording this session's choices.    |

## Section 1 — Repository structure

```
/
├── README.md            method-first pitch + loop diagram + usage   (no frontmatter)
├── LICENSE              MIT
├── CLAUDE.md            entry point                                 (no frontmatter)
├── CONSTITUTION.md      5 principles as hard invariants + authoring rules
├── INDEX.md             generated manifest + reading paths
├── GLOSSARY.md          shared vocabulary
├── method/             overview, principles, brainstorming, librarian, combining (+CLAUDE.md)
├── conventions/        frontmatter, changelog, naming, directory-claude-md (+CLAUDE.md)
├── templates/          CONSTITUTION/directory-CLAUDE/adr/spec/design-doc templates (+CLAUDE.md)
├── decisions/          adr-0001, adr-0002 (+CLAUDE.md)
├── skill/              SKILL.md, CLAUDE.md, scripts/{build_index.py, validate_frontmatter.py}
├── mcp-server/         README.md (design only)
└── examples/           todo-cli/{vibe, design, spec, plan} (+CLAUDE.md)
```

The root stays minimal. Every directory gets a tiny `CLAUDE.md` (the `scripts/`
subdir is covered by `skill/CLAUDE.md` to avoid CLAUDE.md proliferation).

## Section 2 — Single source of truth

- The **five operating principles** are authored once, in `method/principles.md`.
  `CONSTITUTION.md` restates them as binding invariants because it is the
  non-compressible home an agent always loads; every other reference links.
- **Brainstorming** (Part 3) is canonical in `method/brainstorming.md`;
  **Librarian** (Part 4) in `method/librarian.md`.
- `SKILL.md` and all `CLAUDE.md` files stay brief and link to `method/` —
  they never restate the method.
- The **frontmatter schema** lives only in `conventions/frontmatter.md`.

Note: the principles deliberately appear in three places — `method/principles.md`
(canonical body), `CONSTITUTION.md` (binding, non-compressible), and `SKILL.md`
(inline, non-compressible). This is the one sanctioned exception to "no
duplication," justified by the rule that hard rules must live in
non-compressible places. The canonical wording is `method/principles.md`; the
other two are intentional mirrors and must be kept in sync.

## Section 3 — Conventions

Every `.md` file except `README.md` and per-directory `CLAUDE.md` carries the
Part-6 YAML frontmatter (`title, area, status, version, updated, depends_on?,
summary`). Living docs append a `## Changelog`. Template files carry their own
real frontmatter and present the copy-paste body inside a fenced ```markdown
block, so the validator reads the file's frontmatter and not the template's.

`area` enum: `method | conventions | templates | skill | decisions | root |
examples | specs`. (`specs` covers process/spec artifacts such as this file and
the example's spec/design.)

## Section 4 — Skill & tooling

`skill/SKILL.md` has `name` + `summary` frontmatter, states the loop as a short
checklist linking `method/`, embeds the five principles inline
(non-compressible), and makes explicit: no code/scaffolding/implementation skill
until a design is approved; the only skill invoked after brainstorming is
`writing-plans`.

Two stdlib-only Python scripts:

- `build_index.py` — walks curated directories, parses frontmatter, regenerates
  `INDEX.md` (manifest table: path/area/status/version/updated/summary, plus
  reading paths). Excludes `README.md`, all `CLAUDE.md`, `INDEX.md`, and `docs/`.
- `validate_frontmatter.py` — lints required fields and enum values; exits
  non-zero on any violation so it can gate CI.

## Section 5 — MCP server (design only)

`mcp-server/README.md` specifies a local, read-only server that enforces
progressive disclosure at the transport layer. Tool surface:

- `list_docs` → array of ~100-token frontmatter summaries.
- `get_doc(path)` → full body of one document.
- `search_docs(area?, status?)` → filtered summaries.
- `get_constitution` → the constitution body.

All tools are read-only (side-effect class: read). No runnable code this session.

## Section 6 — Worked example & process artifact

`examples/todo-cli/` demonstrates one vibe → design → spec → plan:
`vibe.md`, `2026-06-15-todo-cli-design.md`, `spec.md`, `plan.md`. The scaffold's
own design doc (this file) lives at the Brainstorming-prescribed path and is kept
out of the manifest.

## Section 7 — Build / validate flow

After authoring: `validate_frontmatter.py` (lint) → `build_index.py` (generate
INDEX) → commit. No PR unless requested.

## Non-goals

- No runnable MCP server.
- No implementation of the example todo CLI (only its planning artifacts).
- No CI configuration beyond making the validator CI-ready.

## Changelog

- 2026-06-15 — Initial design, approved section-by-section before authoring.
