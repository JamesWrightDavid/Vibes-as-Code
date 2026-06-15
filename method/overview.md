---
title: What Vibes as Code Is
area: method
status: stable
version: 1.0
updated: 2026-06-15
depends_on: [method/principles.md]
summary: >
  Overview of Vibes as Code — a method of human-in-the-loop ideation that
  compiles rough vibes into version-controlled, agent-navigable structure — and
  the loop diagram connecting its Brainstorming and Librarian halves.
---

# What Vibes as Code Is

**Vibes as Code** is a method of human-in-the-loop ideation. It lets a human
develop version-controlled ideas (in GitHub) that become structure — highly
AI-readable artifacts. It is a way to manage context using *scoped knowledge*:
ideas are captured, refined through dialogue, and laid down as small,
well-bounded documents an AI agent can discover cheaply and load on demand.

A **vibe** — a rough intent, a half-formed direction, a feeling about how
something should work — is treated as a first-class input. It is progressively
*compiled* through collaborative dialogue into a design, then a spec, and finally
an implementation plan. The vibe never skips straight to code.

## A design-planning system with two halves

Vibes as Code is a system with two halves that share one set of principles (see
[principles.md](principles.md)):

- The **front half** turns vibes into approved designs — the
  [Brainstorming](brainstorming.md) method.
- The **back half** lays those designs down as agent-navigable structure — the
  [Librarian](librarian.md) method.

How they join into one loop is described in [combining.md](combining.md).

## The loop

```
vibe → [Brainstorming] → approved design/spec → [Librarian] → agent-navigable repo → implementation plan
       (one Q at a time,    (versioned, in git)     (split, frontmatter,                 (writing-plans)
        2–3 approaches,                               single source of truth,
        approval gates)                               CLAUDE.md per dir)
```

- **vibe** — the rough intent the human brings.
- **Brainstorming** — collaborative dialogue, one question at a time, 2–3
  approaches with a recommendation, approval gates after each section.
- **approved design/spec** — written to git, versioned, reviewed.
- **Librarian** — the design is split into small bounded docs, given
  frontmatter, indexed, and made discoverable.
- **agent-navigable repo** — progressive disclosure is now structural.
- **implementation plan** — the terminal handoff: invoke the `writing-plans`
  skill. No other implementation skill is invoked.

## Why it works

The method aligns how humans think (start rough, refine in conversation) with
how agents read (cheaply discover, load on demand). The artifact the human
produces while thinking *is* the artifact the agent later navigates. Planning is
not overhead paid before the real work — it is the real work, captured.

## Changelog

- 2026-06-15 — Initial overview and loop diagram.
