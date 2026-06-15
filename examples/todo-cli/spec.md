---
title: Todo CLI — Spec
area: specs
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [examples/todo-cli/2026-06-15-todo-cli-design.md]
summary: >
  The living spec for the todo CLI worked example — requirements, the storage
  contract, command behaviors, and acceptance criteria.
---

# Todo CLI — Spec

The living spec laid down from the [approved design](2026-06-15-todo-cli-design.md).
A design doc is a snapshot of a decision; this spec is what evolves as the
feature does.

## Requirements

- `todo add "<text>"` — append a task; print `Added: <text>`.
- `todo list` — print each task on its own line, 1-based, e.g. `1. [ ] buy milk`.
- `todo done <n>` — mark task `n` done (prefix `[x] `); print `Done: <text>`.

## Storage contract

- File: `~/.todos`, UTF-8, one task per line.
- A task is the raw text; a done task's line begins with `[x] `.
- Missing file ⇒ empty list; created on first write.

## Command behavior

| Command | Success | Failure |
| ------- | ------- | ------- |
| `add`   | exit 0, store gains a line | — |
| `list`  | exit 0; empty store prints `No tasks.` | — |
| `done n`| exit 0, line `n` prefixed `[x] ` | out-of-range ⇒ exit 1 + message |

## Acceptance criteria

- [ ] `add` then `list` shows the new task as not done.
- [ ] `done 1` then `list` shows task 1 as `[x]`.
- [ ] `done 99` on a 1-task store exits 1 with a friendly message.
- [ ] `list` on a fresh machine (no `~/.todos`) prints `No tasks.` and exits 0.

## Open questions

None — resolved during the design pass.

## Changelog

- 2026-06-15 — Initial spec from the approved design.
