---
title: What Are Agent Skills
status: learning
created: 2026-06-15T00:00:00.000Z
desc: >-
  The built-in answer to progressive disclosure: folders of instructions agents
  discover by name + description, loading the full content only when needed.
tags:
  - claude-code
  - steering
  - skills
  - context-engineering
sources:
  - >-
    https://www.aihero.dev/cohorts/ai-coding-for-real-engineers-with-claude-code-2026-04
  - raw/day-2-steering/agent-skills.md
related:
  - /day-2-steering/progressive-disclosure.md
  - /day-2-steering/agents-md-files.md
  - /day-2-steering/skills-for-steering.md
first_seen: log/2026-06-15
first_seen_label: 2026-06-15 · Day 2 Steering
order: 4
type: concept
description: >-
  Agent Skills are the community-standard mechanism for progressive disclosure
  when steering agents: an open, cross-agent format of folders holding
  instructions, scripts, and resources. By default the agent sees only each
  skill's name + description; it discovers and loads the full body on demand.
  Front matter (disable-model-invocation / user-invocable) splits them into
  agent-invoked vs user-invoked.
timestamp: 2026-06-15T00:00:00.000Z
---

The previous lessons were "not very kind to AGENTS.md" — it dumps everything into the
[global scope](/day-2-steering/agents-md-files.md). Agent Skills are the **built-in, community-
accepted way to do [progressive disclosure](/day-2-steering/progressive-disclosure.md)** when
steering agents.

## What a skill is

> [!IMPORTANT] An open, cross-agent format
> Agent Skills are **folders of instructions, scripts, and resources that agents can discover.**
> The format is open and accepted across coding agents (Claude Code included) — Anthropic invented
> it, then gave it away. The key word is **discover**: the agent isn't *forced* to take the
> information in, but it's somewhere it can easily find.

## How they deliver progressive disclosure

Take the [blobs example](/day-2-steering/progressive-disclosure.md): before, all the React Router
rules, all the front-end rules, all the database rules were forced into context at once. Refactor
each group into its own skill with a little metadata — *"use this when you need help with React
Router / front-end / Drizzle"* — and:

```text title="By default the agent sees only the metadata"
react-router   — "use when working with the React Router framework"
front-end      — "use when writing front-end code"
database       — "use when writing database / Drizzle code"
```

If it chooses to, mid-session it calls the skill and **bam — all that skill's instructions become
available.** So skills "progressively disclose instructions" and effectively build a *user
interface* of everything the agent might need to know.

## Anatomy: SKILL.md front matter

A skill is a `SKILL.md` with front matter carrying a **name** and **description** — and by default
*only those two fields* are visible to the agent until it opens the skill. Matt's example
`pnpm-not-found`:

```yaml title="SKILL.md"
---
name: pnpm-not-found
description: Fix pnpm command not found errors by enabling corepack. Use this when pnpm cannot be found, corepack errors appear or the package manager is missing.
---
```

The body then explains the fix (run `corepack enable`). It's a **perfect skill candidate**: too rare
to justify a line in the global CLAUDE.md, but high-leverage when it does happen. His second example,
`better-sqlite-3-rebuild`, is the same shape — *"use when seeing errors about the better-sqlite3
native module"* → run `pnpm rebuild` on a Node-module version mismatch.

> [!NOTE] Project-scoped vs user-scoped
> Like CLAUDE.md, skills can live **inside the project** (`.claude/skills/…`) or be scoped
> **globally to your user**. Project-scoped skills are far easier to share with teammates.

## Skills can disclose further, inside themselves

Progressive disclosure nests. A skill can bundle extra files — a `script.sh`, more docs, even images
— anything on the filesystem — and reference them from `SKILL.md` with a **plain markdown link** the
LLM can follow. You could, in principle, put the *entire* React Router documentation behind one
skill. The high-leverage content stays bundled but hidden until followed.

## Two kinds of skill

| Skill type | Who invokes it | Use case |
| --- | --- | --- |
| **Agent-invoked** | The LLM | Help the agent finish its task — validation rules, framework guidance (the `pnpm`/`sqlite` examples) |
| **User-invoked** | The human | Change agent behaviour — write a PRD, run TDD, plan a refactor |

List them with **`/skills`**; invoke one the same way you invoke any command. Which kind a skill is
gets controlled by **front matter**, not (as Matt originally taught) by omitting name/description:

> [!WARNING] Correction from the lesson ("Edit Matt here")
> Name and description are **required** if you want to distribute a skill — omitting them makes it
> **invalid**. To control invocation, use explicit flags instead:
> - `disable-model-invocation: true` → the description is hidden from Claude; the skill appears
>   **only in the user's** list (user-invoked only).
> - `user-invocable: false` → it **won't** appear in the command list; **only the LLM** can invoke
>   it (which suits `better-sqlite-rebuild` — you'd never call it by hand mid-session).

## The takeaway

Agent Skills are a **mechanism for steering the LLM via progressive disclosure** — two groups,
user-invoked and LLM-invoked. The next lesson,
[Using Skills For Steering](/day-2-steering/skills-for-steering.md), puts this to work by extracting
the fat CLAUDE.md coding standards into a skill.
