# skill/

The packaged, universal Vibes as Code skill and its build/validate tooling.
`SKILL.md` stays brief and links to [method/](../method/CLAUDE.md) — it never
restates the method.

## Files

- `SKILL.md` — the universal skill (loop checklist, five principles inline, hard
  rules).
- `scripts/build_index.py` — regenerate `INDEX.md` from frontmatter across the
  repo.
- `scripts/validate_frontmatter.py` — lint frontmatter for required fields and
  enum values; exits non-zero on failure.

## Running the tooling

```sh
python3 skill/scripts/validate_frontmatter.py   # lint; non-zero on any violation
python3 skill/scripts/build_index.py            # regenerate INDEX.md
```

Both use the Python standard library only. Run them from the repo root.

## Editing rules

- `SKILL.md` is a living doc: bump `version`/`updated` and append to
  `## Changelog`. Its inline copy of the five principles mirrors
  `method/principles.md` — keep them in sync.
- `scripts/` has no separate CLAUDE.md by design; it is documented here.
- The validator must match `conventions/frontmatter.md`; change both together.
- After editing any doc, regenerate `INDEX.md`.
