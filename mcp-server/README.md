# Vibes as Code — Local MCP Server (design)

**Status: designed, not implemented.** This document specifies a local
[Model Context Protocol](https://modelcontextprotocol.io) server that serves the
repository's scoped knowledge to agents on demand. See
[ADR-0002](../decisions/adr-0002-mit-license-and-design-only-mcp.md) for why it
is design-only this session.

## Purpose

Make [progressive disclosure](../method/principles.md) enforced by the
*transport*, not just by convention. Today an agent must trust itself to read
`INDEX.md` summaries before opening bodies. With the server, the cheap discovery
surface (summaries) and the expensive surface (bodies) are *separate tool calls*,
so an agent physically cannot load a body without first choosing it from a
summary.

## Tool surface

All tools are **read-only** (side-effect class: read). The server never writes,
deletes, or mutates repo state.

| Tool | Input | Returns | Side effects |
| ---- | ----- | ------- | ------------ |
| `list_docs` | _(none)_ | Array of ~100-token entries: `{path, title, area, status, version, updated, summary}` for every manifest-eligible file. | read |
| `get_doc` | `path` | Full body (and frontmatter) of one document. Errors if the path is not manifest-eligible. | read |
| `search_docs` | `area?`, `status?` | Same entry shape as `list_docs`, filtered by area and/or status. | read |
| `get_constitution` | _(none)_ | The full body of `CONSTITUTION.md`. | read |

### Notes on each tool

- **`list_docs`** is the discovery surface. It returns *only* frontmatter-derived
  summaries — never bodies — so the listing stays cheap. It is the server-side
  equivalent of reading `INDEX.md`.
- **`get_doc`** is the load-on-demand surface. It accepts only paths that
  `list_docs` would return (the same exclusion rules as the tooling: no
  `README.md`, `CLAUDE.md`, `INDEX.md`, or `docs/`).
- **`search_docs`** lets an agent narrow by `area` (e.g. `method`,
  `conventions`, `decisions`) or `status` (e.g. `locked` to find ADRs) without
  pulling bodies.
- **`get_constitution`** is a dedicated tool because the constitution is the one
  document every agent should load in full, every time (Principle 5).

## Data source

The server reads the same frontmatter the tooling reads, via the shared parser in
[`skill/scripts/_frontmatter.py`](../skill/scripts/_frontmatter.py). It does not
maintain a separate index; `list_docs`/`search_docs` are computed from the live
files (optionally cached) so the server can never drift from the repo.

## Implementation sketch (for later)

- Language: Python, MCP server SDK; reuse `_frontmatter.py` for parsing and the
  manifest-eligibility rules — single source of truth with the scripts.
- Transport: local stdio.
- No authentication (local, read-only).
- Each tool maps directly to the table above; bodies are read straight from disk.

When asked to implement, build against this surface unchanged.
