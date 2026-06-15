# decisions/

Architecture Decision Records — immutable, append-only records of locked
decisions. See [method/principles.md](../method/principles.md) (Principle 4) and
the [ADR template](../templates/adr.template.md).

## Files

- `adr-0001-adopt-vibes-as-code.md` — this repo is built using the method.
- `adr-0002-mit-license-and-design-only-mcp.md` — MIT license; MCP design only.

## Editing rules

- ADRs are **immutable**. Never edit an accepted decision.
- To change a decision, add a new `adr-NNNN-*.md` that supersedes the old one,
  and set the old one's `status: superseded`.
- Number sequentially; never reuse a number.
- After adding an ADR, regenerate `INDEX.md` (`skill/scripts/build_index.py`).
