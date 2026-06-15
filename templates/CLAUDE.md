# templates/

Copy-paste starters for the artifacts a Vibes as Code repo uses. Each template
carries its own real frontmatter; the part you copy is inside a fenced
```markdown block so the validator reads the template file, not the example.

## Files

- `CONSTITUTION.template.md` — the project's hard-rules file.
- `directory-CLAUDE.template.md` — a per-directory CLAUDE.md.
- `adr.template.md` — an immutable Architecture Decision Record.
- `spec.template.md` — a living feature spec.
- `design-doc.template.md` — the design doc produced by Brainstorming.

## Editing rules

- Living docs: bump `version`/`updated` and append to `## Changelog`.
- Keep templates in sync with their source-of-truth docs (e.g.
  `conventions/frontmatter.md`); change both together.
- After editing, regenerate `INDEX.md` (`skill/scripts/build_index.py`).
