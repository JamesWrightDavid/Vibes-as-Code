# CLAUDE.md — Entry Point

You are in the **Vibes as Code** repository. Orient cheaply, then load on demand.

## Read first, every session

1. **[INDEX.md](INDEX.md)** — the manifest: every document's path, area, status,
   and ~100-token summary, plus reading paths. Discover what exists here without
   opening bodies.
2. **[CONSTITUTION.md](CONSTITUTION.md)** — the hard rules. Always load this in
   full; never summarize it away.

## Then load on demand

- New to the idea → [method/overview.md](method/overview.md).
- Running the loop on a project → [skill/SKILL.md](skill/SKILL.md).
- Authoring docs here → [conventions/](conventions/CLAUDE.md).
- Why a choice was made → [decisions/](decisions/CLAUDE.md).

## Working rules

- Follow the conventions in [conventions/](conventions/CLAUDE.md) for every file
  you create or edit.
- After editing docs, run `python3 skill/scripts/validate_frontmatter.py`, then
  `python3 skill/scripts/build_index.py` to regenerate `INDEX.md`.
- `INDEX.md` is generated — do not hand-edit it.
