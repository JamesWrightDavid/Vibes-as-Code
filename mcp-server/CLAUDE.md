# mcp-server/

Design (not implementation) for the local MCP server that serves this repo's
scoped knowledge to agents and enforces progressive disclosure at the transport
layer.

## Files

- `README.md` — the server design: read-only tool surface (`list_docs`,
  `get_doc`, `search_docs`, `get_constitution`) and implementation sketch.

## Editing rules

- This directory is design-only until implementation is requested
  (see [ADR-0002](../decisions/adr-0002-mit-license-and-design-only-mcp.md)).
- Any implementation must reuse `skill/scripts/_frontmatter.py` so the server's
  manifest never drifts from the tooling's.
