---
title: ADR-0002 — MIT license and design-only MCP server
area: decisions
status: locked
version: 1.0
updated: 2026-06-15
summary: >
  The framework is released under MIT; the local MCP server is designed and
  documented this session but not implemented (read-only tool surface specified).
---

# ADR-0002 — MIT license and design-only MCP server

- **Date:** 2026-06-15
- **Status:** accepted

## Context

Two choices made while scaffolding needed to be locked: the open-source license,
and how far to take the local MCP server that will serve the repo's scoped
knowledge to agents.

## Decision

1. **License: MIT.** Permissive, simplest, most common for dev tooling and docs;
   maximizes adoption and reuse across the mostly-Markdown content and the small
   Python scripts.
2. **MCP server: design only.** [mcp-server/README.md](../mcp-server/README.md)
   specifies the read-only tool surface (`list_docs`, `get_doc`, `search_docs`,
   `get_constitution`) that enforces progressive disclosure at the transport
   layer. No runnable server code ships this session.

## Consequences

- A `LICENSE` file (MIT) sits at the repo root.
- The MCP server can be implemented later directly against the documented surface
  without re-deciding the design.
- Progressive disclosure remains enforced by convention (frontmatter + INDEX)
  until the server exists.

## Alternatives considered

- **Apache-2.0 / CC BY 4.0 / no license** — rejected; MIT best fits a small
  mixed docs-plus-scripts project aiming for broad adoption.
- **Build a working MCP stub now** — deferred to keep scope to one plan and avoid
  maintaining server code before the doc surface settles.
