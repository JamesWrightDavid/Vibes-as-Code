---
title: Brainstorming — Turning Ideas into Designs
area: method
status: stable
version: 1.1
updated: 2026-06-15
depends_on: [method/principles.md, method/overview.md]
summary: >
  The Brainstorming method (front half of the loop): refine a vibe into an
  approved, version-controlled design through one-question-at-a-time dialogue,
  2–3 approaches, and approval gates — no implementation until the design is approved.
---

# Brainstorming — Turning Ideas into Designs

Help turn ideas into fully formed designs and specs through natural
collaborative dialogue. Start by understanding the current project context, then
ask questions one at a time to refine the idea. Once you understand what you're
building, present the design and get user approval.

> **Hard rule.** Do NOT invoke any implementation skill, write any code,
> scaffold any project, or take any implementation action until you have
> presented a design and the user has approved it. This applies to EVERY project
> regardless of perceived simplicity.

## Anti-pattern: "This is too simple to need a design"

Every project goes through this process. A todo list, a single-function utility,
a config change — all of them. "Simple" projects are where unexamined
assumptions cause the most wasted work. The design can be short (a few sentences
for truly simple projects), but you MUST present it and get approval. See
[examples/todo-cli](../examples/todo-cli/) for the canonical demonstration.

## Checklist

Create a task for each; complete in order.

1. **Explore project context** — check files, docs, recent commits.
2. **Offer visual companion** (if the topic will involve visual questions) — in
   its own message, not combined with a clarifying question.
3. **Ask clarifying questions** — one at a time; understand purpose,
   constraints, success criteria.
4. **Propose 2–3 approaches** — with trade-offs and your recommendation.
5. **Present design** — in sections scaled to their complexity; get approval
   after each section.
6. **Write design doc** — save to the project's spec location (default
   `specs/YYYY-MM-DD-<topic>-design.md`) and commit.
7. **Spec self-review** — inline check for placeholders, contradictions,
   ambiguity, scope.
8. **User reviews written spec** — ask the user to review the spec file before
   proceeding.
9. **Transition to implementation** — invoke `writing-plans` to create the
   implementation plan.

The terminal state is invoking `writing-plans`. Do NOT invoke any other
implementation skill.

## Understanding the idea

- Check the current project state first (files, docs, recent commits).
- Before asking detailed questions, assess scope: if the request describes
  multiple independent subsystems, flag this immediately. Don't refine details
  of a project that needs decomposition.
- If too large for a single spec, help decompose into sub-projects: what are the
  independent pieces, how do they relate, what order to build? Each sub-project
  gets its own spec → plan → implementation cycle. Brainstorm the first
  sub-project through the normal flow.
- For appropriately-scoped projects, ask questions one at a time. Prefer
  multiple-choice. One question per message. Focus on purpose, constraints,
  success criteria.

## Exploring approaches

Propose 2–3 approaches with trade-offs. Lead with your recommendation and
reasoning.

## Presenting the design

Scale each section to its complexity (a sentence to ~200–300 words). Ask after
each section whether it looks right. Cover architecture, components, data flow,
error handling, testing. Go back and clarify when something doesn't make sense.

## Design for isolation and clarity

Break the system into smaller units that each have one clear purpose,
communicate through well-defined interfaces, and can be tested independently. For
each unit answer: what does it do, how do you use it, what does it depend on? If
you can't understand a unit without reading its internals, or can't change
internals without breaking consumers, the boundaries need work.

## Working in existing codebases

Explore current structure first; follow existing patterns. Include targeted
improvements where existing problems affect the work; don't propose unrelated
refactoring.

## After the design — documentation

Write the validated spec to the project's spec location (default
`specs/YYYY-MM-DD-<topic>-design.md`; the host's `CONSTITUTION.md` or conventions
may override). Commit it.

## Spec self-review (fresh eyes)

1. **Placeholder scan** — fix any TBD/TODO/vague.
2. **Internal consistency** — sections must not contradict; architecture matches
   features.
3. **Scope check** — focused enough for one plan, or decompose.
4. **Ambiguity check** — pick one interpretation and make it explicit.

Fix inline, then move on.

## User review gate

After the review loop passes, ask: *"Spec written and committed to `<path>`.
Please review it and let me know if you want to make any changes before we start
writing out the implementation plan."* Wait for the response; on changes, fix
and re-run the review loop. Only proceed once approved.

## Implementation

Invoke `writing-plans` to create a detailed implementation plan. Do NOT invoke
any other skill.

## Key principles

One question at a time; multiple choice preferred; YAGNI ruthlessly; always
explore 2–3 alternatives; incremental validation (approve before moving on); be
flexible.

## Visual companion

A browser-based companion for mockups/diagrams/visual options — a tool, not a
mode. Offer it once, in its own message with NO other content, when upcoming
questions will be visual:

> *"Some of what we're working on might be easier to explain if I can show it to
> you in a web browser. I can put together mockups, diagrams, comparisons, and
> other visuals as we go. This feature is still new and can be token-intensive.
> Want to try it? (Requires opening a local URL)"*

Wait for the response; if declined, go text-only. Even after acceptance, decide
per question: use the browser for content that IS visual (mockups, wireframes,
layout comparisons, architecture diagrams); use the terminal for text
(requirements, conceptual choices, tradeoff lists, scope decisions). A UI topic
is not automatically a visual question.

## Changelog

- 2026-06-15 — Initial authoring of the canonical Brainstorming method.
- 2026-06-15 — Generalized the design-doc path from the Superpowers-specific
  `docs/superpowers/specs/` to the project's spec location (default `specs/`).
