---
title: Using Skills For Steering
status: learning
created: 2026-06-15T00:00:00.000Z
desc: >-
  The payoff exercise: use /write-a-skill to extract the 99-line CLAUDE.md
  coding standards into a /coding-standards skill — a 5-line pointer + five
  reference files loaded on demand.
tags:
  - claude-code
  - steering
  - skills
  - context-engineering
sources:
  - >-
    https://www.aihero.dev/cohorts/ai-coding-for-real-engineers-with-claude-code-2026-04
  - raw/day-2-steering/skills-for-steering.md
related:
  - /day-2-steering/agent-skills.md
  - /day-2-steering/progressive-disclosure.md
  - /day-2-steering/steering-with-claude-md.md
  - /day-2-steering/agents-md-files.md
first_seen: log/2026-06-15
first_seen_label: 2026-06-15 · Day 2 Steering
order: 5
type: concept
description: >-
  The hands-on payoff of the steering arc: use a skill (/write-a-skill) to write
  a skill. Extract the codebase's fat 99-line CLAUDE.md of coding standards into
  a /coding-standards skill — a hub SKILL.md plus five reference files grouped by
  layer — and shrink CLAUDE.md to a 5-line pointer. Progressive disclosure, made
  real.
timestamp: 2026-06-15T00:00:00.000Z
---

This is where the whole arc lands: [AGENTS.md](/day-2-steering/agents-md-files.md) →
[progressive disclosure](/day-2-steering/progressive-disclosure.md) →
[agent skills](/day-2-steering/agent-skills.md) → **now use them to steer.** It directly resolves
the wrinkle flagged on the [steering page](/day-2-steering/steering-with-claude-md.md): that
~99-line CLAUDE.md loaded on every request.

## The exercise: use a skill to write a skill

> [!IMPORTANT] The premise
> "The best way to learn how to write a skill? **Use a skill to write a skill.**" The repo ships a
> `/write-a-skill` skill (commit `04.05.01`); you use it to build a `/coding-standards` skill that
> extracts every rule out of CLAUDE.md.

The problem being fixed: every request currently drags in **all hundred-plus lines** of CLAUDE.md —
wasteful context. The goal is to make those standards **available when needed, not pushed by
default**: organize into progressively-disclosed sections, easy for the LLM to find, then delete
them from CLAUDE.md and leave a reference.

Steps: activate `/write-a-skill` → describe what you want (extract standards, progressively disclose,
easy to find, don't load by default) → **have a conversation** (this is where skill-writing skill
develops — ask clarifying questions, iterate on structure) → review against Matt's solution →
delete the standards from CLAUDE.md, leaving only a pointer.

## What `/write-a-skill` teaches (commit `04.05.01`)

The skill encodes the craft of skill-writing. The load-bearing rules:

> [!TIP] The description is the only thing the agent sees
> When deciding which skill to load, the agent reads **only the description** (surfaced in the
> system prompt next to every other skill). So make it earn its place: third person, ≤1024 chars,
> **first sentence = what it does, second = "Use when [specific triggers]."**
> Good: *"Extract text and tables from PDF files… Use when working with PDF files or when user
> mentions PDFs, forms, or document extraction."* Bad: *"Helps with documents."*

Plus: keep **SKILL.md under 100 lines**; **split into reference files** when it grows past that or
spans distinct domains; add **scripts** for deterministic ops (saves tokens, more reliable); keep
references **one level deep**; no time-sensitive info.

## Matt's solution: the `/coding-standards` skill (commit `04.05.02`)

A textbook two-level disclosure. The **hub `SKILL.md`** holds only routing — name, description, and
a list of five references with a one-line "when to load":

```md title=".claude/skills/coding-standards/SKILL.md"
---
name: coding-standards
description: Project coding standards for this codebase. Use whenever writing or reviewing code in this repo, conducting a code review, or implementing any feature.
---
# Coding standards
Load the reference file(s) that match the area you're touching. For reviews or anything
spanning the stack, load all five.
## References
- typescript.md — function signatures, `any`, import aliases
- database.md — ids, timestamps, booleans, soft deletes, prices, db instance
- services-and-testing.md — service result pattern, vitest setup, db mocking
- routes-and-forms.md — React Router v7, validation, discriminated unions, auth
- frontend-and-ui.md — `cn()`, shadcn layout, `formatPrice`
```

The actual rules live in **five reference files, loaded only when relevant** — exactly the
"group by relevance" picture from progressive disclosure:

| Reference | What it carries |
| --- | --- |
| `typescript.md` | object params for same-typed args; no `any`; `~/*` import alias |
| `database.md` | integer autoincrement ids; ISO-string timestamps; `mode:"boolean"`; soft deletes; cents + `formatPrice()` |
| `services-and-testing.md` | `*Service.ts` needs `.test.ts`; `{ ok }` result pattern; `vi.mock("~/db")` **before** importing the service |
| `routes-and-forms.md` | RR v7 routing (no logic in routes); `parseFormData`/`parseParams`; Zod `discriminatedUnion("intent")`; cookie auth |
| `frontend-and-ui.md` | `cn()`; shadcn in `ui/`, custom in `components/`; `formatPrice()` |

> [!NOTE] These are the exact rules from the steering lesson
> The object-parameters rule that won the [bookmarks fight](/day-2-steering/steering-with-claude-md.md)
> is now `typescript.md`'s first entry. The standards didn't change — they just moved out of the
> always-on file and behind a pointer.

## The result: 99 lines → 5

After the refactor, CLAUDE.md is gutted from a flat 99-line list of ~18 rules down to a pointer:

```md title="CLAUDE.md (after 04.05.02)"
# Coding standards

All coding standards for this project live in the `coding-standards` skill at
`.claude/skills/coding-standards/`.

**Load that skill** before writing code, reviewing changes, or answering questions about conventions.
```

Same knowledge, available on demand, **off the always-on context budget.** That's progressive
disclosure made real — and the answer to "keep CLAUDE.md tiny" without losing any of the rules.

## Context pointers — the mental model

Matt's framing in the solution: the whole setup is **"like a file system where the agent can pull
more information as it needs."** Each little link in the chain is a **context pointer** — something
that points at content the agent *might* want to pull into context.

```text title="The pull chain"
agent → skill description → SKILL.md → reference file
        (always visible)    (one hop)   (one more hop)
```

> [!TIP] Double duty: point at the skill twice
> Leaving a pointer in CLAUDE.md is deliberate. Now the skill is reachable from **two** context
> pointers — the **CLAUDE.md line** *and* the always-loaded **skill description** — which makes it
> **more likely to get picked up** when relevant. The CLAUDE.md pointer isn't redundant with the
> skill; it's a second road to it.

Because the rules live in reference files behind these pointers, **growing a reference file never
bloats the parent's context** — the agent only loads what it needs, when it needs it.

> [!NOTE] Tighten the description, it's always-on
> The skill *description* is the one part that loads into context by default, so Matt trims it: from
> "Project coding standards for this **React Router v7 + Drizzle + SQLite** codebase…" down to
> "Project coding standards for this codebase…", and drops belt-and-braces lines like "read the
> relevant reference file before producing code" (implied by the skill's purpose).

## Why this pattern is worth it

A way to build up documentation of what you want your codebase to look like **without drowning
CLAUDE.md** — and something you can **share across an org** so every repo follows the same standards:

- **Organized by domain** — each reference file covers one area
- **Lightweight** — the always-on description stays concise
- **Reusable** — share across teams and projects
- **Scalable** — reference files grow without bloating the parent context

In practice, reach for it on manual reviews too: *"Review this code, use the /coding-standards
skill."*
