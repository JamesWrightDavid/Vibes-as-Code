# method/

The Vibes as Code method itself, one topic per file. This is the canonical home
of the method; `SKILL.md`, `CONSTITUTION.md`, and every other `CLAUDE.md` link
here rather than restating.

## Files

- `overview.md` — what Vibes as Code is + the loop diagram.
- `principles.md` — the five operating principles (canonical source).
- `brainstorming.md` — front half: turning vibes into approved designs.
- `librarian.md` — back half: laying designs down as structure.
- `combining.md` — how the two halves form one loop.

## Editing rules

- Keep each file to one topic, ~300 lines max.
- `principles.md` is canonical; its mirrors in `CONSTITUTION.md` and
  `skill/SKILL.md` must be updated in the same change.
- These are living docs: bump `version`/`updated` and append to `## Changelog`.
- After editing, regenerate `INDEX.md` (`skill/scripts/build_index.py`).
