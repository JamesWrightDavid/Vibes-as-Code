---
title: Todo CLI — Implementation Plan
area: examples
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [examples/todo-cli/spec.md]
summary: >
  The implementation plan a writing-plans handoff would produce for the todo CLI
  — ordered, testable steps — closing the worked example's vibe→plan loop.
---

# Todo CLI — Implementation Plan

This is the terminal artifact of the loop: what the `writing-plans` handoff
produces from the [spec](spec.md). It is illustrative — the example stops here,
since the point is the *method*, not shipping a todo app.

## Steps

1. **Storage module.** `load(path) -> list[str]` (missing file ⇒ `[]`),
   `save(path, tasks)`. Test against a temp file: round-trip, and missing-file ⇒
   empty.
2. **`add` handler.** Append text, save, print `Added: <text>`. Test: store gains
   exactly one line.
3. **`list` handler.** Print 1-based `N. [ ]`/`[x] <text>`; empty ⇒ `No tasks.`.
   Test both branches.
4. **`done` handler.** Validate `1 ≤ n ≤ len`; prefix `[x] `; out-of-range ⇒
   message + exit 1. Test in-range and out-of-range.
5. **CLI wiring.** `argparse` with `add`/`list`/`done` subcommands dispatching to
   the handlers; default store `~/.todos`. Test argument parsing.
6. **Acceptance pass.** Run the four acceptance criteria from the spec end-to-end.

## Done when

All four spec acceptance criteria pass and every handler has a unit test.

## Changelog

- 2026-06-15 — Initial plan closing the worked example.
