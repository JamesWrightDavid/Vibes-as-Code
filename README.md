# Vibes as Code

**A method for human-in-the-loop ideation — compile rough vibes into
version-controlled, AI-readable structure.**

A *vibe* — a rough intent, a half-formed direction, a feeling about how something
should work — is a first-class input. Vibes as Code progressively *compiles* it,
through collaborative dialogue, into a design, a spec, and finally an
implementation plan. The vibe never skips straight to code. What you produce
while thinking becomes small, well-bounded documents an AI agent can discover
cheaply and load on demand.

## The loop

```
vibe → [Brainstorming] → approved design/spec → [Librarian] → agent-navigable repo → implementation plan
       (one Q at a time,    (versioned, in git)     (split, frontmatter,                 (writing-plans)
        2–3 approaches,                               single source of truth,
        approval gates)                               CLAUDE.md per dir)
```

It is one system with two halves that share one set of principles:

- **[Brainstorming](method/brainstorming.md)** — the front half: turn vibes into
  approved designs through one-question-at-a-time dialogue, 2–3 approaches, and
  approval gates.
- **[Librarian](method/librarian.md)** — the back half: lay those designs down as
  structure any future agent can navigate at minimal context cost.

How they join: [method/combining.md](method/combining.md).

## The five operating principles

1. **Progressive disclosure is the architecture** — discover in ~100 tokens, load
   bodies on demand.
2. **One topic per file, ~300 lines max.**
3. **Single source of truth, no duplication.**
4. **Decisions are immutable ADRs; specs are living documents.**
5. **Hard rules live in non-compressible places** (`CONSTITUTION.md`).

Full text: [method/principles.md](method/principles.md).

## How to use it

1. **Read** [method/overview.md](method/overview.md) for the idea, then
   [skill/SKILL.md](skill/SKILL.md) for the loop as a checklist.
2. **Run the loop** on your project: brainstorm a vibe into an approved design,
   structure it with the Librarian, hand off to `writing-plans`.
3. **Author your repo** with the [conventions](conventions/CLAUDE.md) and
   [templates](templates/CLAUDE.md); start from
   [`CONSTITUTION.template.md`](templates/CONSTITUTION.template.md).
4. **Keep it navigable** — run `python3 skill/scripts/validate_frontmatter.py`
   and `python3 skill/scripts/build_index.py` to lint and regenerate
   [`INDEX.md`](INDEX.md).

See the method demonstrated end to end in
[examples/todo-cli/](examples/todo-cli/), and the planned local
[MCP server](mcp-server/README.md) that serves this knowledge to agents on
demand.

## Repository map

| Path | What's there |
| ---- | ------------ |
| [`method/`](method/CLAUDE.md) | The method itself, one topic per file. |
| [`conventions/`](conventions/CLAUDE.md) | How to author a Vibes as Code repo. |
| [`templates/`](templates/CLAUDE.md) | Copy-paste starters. |
| [`decisions/`](decisions/CLAUDE.md) | Immutable ADRs. |
| [`skill/`](skill/CLAUDE.md) | The universal skill + build/validate tooling. |
| [`mcp-server/`](mcp-server/README.md) | Local MCP server design (not yet built). |
| [`examples/`](examples/CLAUDE.md) | A tiny worked example. |
| [`CONSTITUTION.md`](CONSTITUTION.md) · [`GLOSSARY.md`](GLOSSARY.md) · [`INDEX.md`](INDEX.md) | Hard rules · vocabulary · manifest. |

## License

[MIT](LICENSE).
