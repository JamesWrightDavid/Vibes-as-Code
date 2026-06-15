# conventions/

How to author a Vibes as Code repo: the rules that make files discoverable and
agent-navigable. These conventions are how the [Librarian](../method/librarian.md)
gets applied in practice.

## Files

- `frontmatter.md` — the YAML frontmatter schema (required fields, enums).
- `changelog.md` — the `## Changelog` format for living docs.
- `naming.md` — file/directory naming rules.
- `directory-claude-md.md` — what every per-directory CLAUDE.md must contain.

## Editing rules

- These are living docs: bump `version`/`updated` and append to `## Changelog`.
- `frontmatter.md` is the single source of truth for the schema; the validator
  (`skill/scripts/validate_frontmatter.py`) must match it — change both together.
- After editing, regenerate `INDEX.md` (`skill/scripts/build_index.py`).
