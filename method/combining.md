---
title: Combining the Two Halves into One Loop
area: method
status: stable
version: 1.1
updated: 2026-06-15
depends_on: [method/brainstorming.md, method/librarian.md]
summary: >
  How Brainstorming and Librarian form a single loop — where one hands off to
  the other, what crosses the boundary, and how the loop repeats per sub-project.
---

# Combining the Two Halves into One Loop

[Brainstorming](brainstorming.md) and [Librarian](librarian.md) are not two
separate activities you choose between. They are the front and back halves of one
loop, sharing the [five principles](principles.md).

## The handoff

```
vibe → [Brainstorming] → approved design/spec → [Librarian] → agent-navigable repo → implementation plan
```

- **Brainstorming produces** one approved, committed design/spec — a single
  document at the project's spec location (default
  `specs/YYYY-MM-DD-<topic>-design.md`).
- **The Librarian consumes** that document and lays it down as structure: split
  into bounded files, frontmatter added, indexed, deduplicated, decisions
  recorded as ADRs.
- **The output** is a repo where progressive disclosure is structural, ready for
  the terminal handoff to `writing-plans`.

## What crosses the boundary

Exactly one thing crosses from front to back: an **approved design**. The
Librarian never re-opens design questions — if it discovers the design is
ambiguous or contradictory, that is a signal to loop back to Brainstorming, not
to invent an answer while structuring.

## Why keep them distinct

The two halves optimize for different things:

| | Brainstorming | Librarian |
|---|---|---|
| Mode | Divergent then convergent dialogue | Convergent structuring |
| Unit of work | The idea | The file/directory |
| Output | One approved design doc | Many bounded, indexed docs |
| Gate | User approval per section | Validator + regenerated index |

Mixing them — structuring while still deciding, or deciding while structuring —
is how repos end up with half-built ideas frozen into their directory layout.

## The loop repeats

For a large effort decomposed into sub-projects (see
[brainstorming.md](brainstorming.md#understanding-the-idea)), the full loop runs
once per sub-project: brainstorm it, structure it, hand it off. The repo grows
one well-bounded increment at a time, and `INDEX.md` is regenerated after each.

## Changelog

- 2026-06-15 — Initial authoring of how the two halves combine.
- 2026-06-15 — Generalized the design-doc path to the project's spec location
  (default `specs/`).
