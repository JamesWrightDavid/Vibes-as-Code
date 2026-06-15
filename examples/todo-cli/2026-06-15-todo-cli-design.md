---
title: Todo CLI — Design
area: specs
status: locked
version: 1.0
updated: 2026-06-15
depends_on: [examples/todo-cli/vibe.md]
summary: >
  The approved design produced by brainstorming the todo CLI vibe — scope,
  chosen approach (plain-text store + argparse), data flow, and error handling.
---

# Todo CLI — Design

The design [Brainstorming](../../method/brainstorming.md) produced from
[the vibe](vibe.md). Each section was presented and approved before this was
written. Short — because the project is small — but present, on purpose.

## Goal

A single-file command-line todo list: add a task, list tasks, mark one done.
Success = a person can capture and complete tasks from the terminal with no setup
beyond having the script.

## Decisions surfaced (that the vibe glossed over)

| Question | Decision |
| -------- | -------- |
| Where are tasks stored? | A plain-text file, one task per line, in `~/.todos`. |
| What does "done" mean? | Prefix the line with `[x] `; keep it (history), don't delete. |
| How are tasks identified? | By 1-based line number shown in `list`. |
| What if the store is missing? | Treat as empty; create on first add. |

## Approaches considered

- **Recommended — plain-text file + `argparse`.** Zero dependencies, human-
  readable store, trivial to test. Trade-off: no concurrent-edit safety (fine for
  one user).
- SQLite store — overkill for a line list; adds schema and migration concerns.
- JSON store — structured, but less human-editable than one-task-per-line and no
  real benefit at this size.

## Architecture

One script, three subcommands (`add`, `list`, `done`) dispatched by `argparse`,
over one storage module with `load() -> list[str]` and `save(list[str])`.

## Data flow

`argv → argparse → command handler → load() → mutate in memory → save()` for
`add`/`done`; `add`/`done` print a confirmation, `list` prints numbered tasks.

## Error handling

- Missing store file → treated as empty list (created on first `save`).
- `done N` with out-of-range `N` → friendly message, exit code 1.
- No subcommand → print usage, exit code 2 (argparse default).

## Testing

`load`/`save` tested against a temp file; each handler tested by calling it with
a temp store and asserting the resulting file contents and printed output.

## Non-goals

Due dates, priorities, editing text, sync, multi-user. (YAGNI.)

## Changelog

- 2026-06-15 — Approved design from the brainstorming pass.
