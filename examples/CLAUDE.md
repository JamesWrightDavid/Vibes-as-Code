# examples/

Worked examples that demonstrate the Vibes as Code loop end to end, so the method
is shown and not just described.

## Files

- `todo-cli/` — one vibe → design → spec → plan for a tiny command-line todo
  list (the canonical "too simple to need a design").

## todo-cli/ contents

- `vibe.md` — the raw seed vibe.
- `2026-06-15-todo-cli-design.md` — the approved design from brainstorming.
- `spec.md` — the living spec laid down from the design.
- `plan.md` — the implementation plan (the `writing-plans` handoff).

## Editing rules

- Examples are living docs: bump `version`/`updated` and append to `## Changelog`.
- Keep each example small; its job is to illustrate the method, not to ship a
  product.
- After editing, regenerate `INDEX.md` (`skill/scripts/build_index.py`).
