---
title: Progressive Disclosure
status: learning
created: 2026-06-15T00:00:00.000Z
desc: >-
  Don't dump every instruction into the global scope. Move detail into separate
  files and link to it from CLAUDE.md — reveal complexity only when a session
  needs it.
tags:
  - claude-code
  - steering
  - agents-md
  - context-engineering
sources:
  - >-
    https://www.aihero.dev/cohorts/ai-coding-for-real-engineers-with-claude-code-2026-04
  - raw/day-2-steering/progressive-disclosure.md
related:
  - /day-2-steering/agents-md-files.md
  - /day-2-steering/steering-with-claude-md.md
  - /day-2-steering/agent-skills.md
  - /day-1-fundamentals/compaction.md
first_seen: log/2026-06-15
first_seen_label: 2026-06-15 · Day 2 Steering
order: 3
type: concept
description: >-
  A CLAUDE.md grown fat with team "sediment" forces narrow, mostly-irrelevant
  rules into every request, where they compete with the prompt. The fix —
  borrowed from UI/UX design — is progressive disclosure: group instructions by
  relevance into separate files and link them from CLAUDE.md, so detail is
  discovered on demand instead of dumped up front.
timestamp: 2026-06-15T00:00:00.000Z
---

The problem this lesson sets up is the natural endpoint of
[a CLAUDE.md that everyone edits](/day-2-steering/agents-md-files.md): Matt takes last lesson's file
and lets it accumulate **sediment** — "as if a bunch of developers had gone in and added their own
ideas." If you share Claude with teammates, you've seen this file.

## Why one big file is the wrong shape

Everything in CLAUDE.md sits in the **global scope** — loaded on *every* request — but most rules
are narrow:

- positional-parameter conventions (irrelevant to front-end-only work)
- service rules (irrelevant if you touch no services)
- "add a new DB id" / "add a new timestamp" (irrelevant unless you touch the database)

So on any given session, most of these instructions don't apply — yet they're all present, and
**they compete with the instructions you give in the prompt** (e.g. the plan).

> [!NOTE] Same disease as auto-compaction
> This is the [sediment](/day-1-fundamentals/compaction.md) problem again, one layer up: stuff
> nobody needs this session still takes up room and dilutes what matters.

## The blobs picture

> [!TIP] Imagine each instruction as a grey blob in the context window
> Some blobs are only relevant to front-end code, some only to database code, some only to React
> Router. Looking at them, it's "funny that we've got them grouped all into one file." It would make
> more sense to **group them by relevance** — because a session needing one piece of React Router
> advice will probably need *more* React Router advice.

## The fix: group by relevance, link from CLAUDE.md

Pull each group into its **own markdown file**, located together, and leave CLAUDE.md holding just
**a set of links** that point to the right grouping when needed:

```text title="Before — everything in the global scope"
CLAUDE.md  ← every rule (front-end + DB + React Router + …) loaded every request
```

```text title="After — link out, load on demand"
CLAUDE.md  ← just links
 ├── react-router rules  (separate .md, linked)
 ├── front-end rules     (separate .md, linked)
 └── database rules      (separate .md, linked)
```

These are plain markdown files; CLAUDE.md uses ordinary markdown links to reach them.

## The concept: progressive disclosure

This is **progressive disclosure**, an idea from UI/UX design:

> [!IMPORTANT] Progressive disclosure of complexity
> Bad UI throws every available action onto one huge screen — like a website menu with a hundred
> flat options. Instead, **reduce the choices up front** and let the user navigate to detail from
> that small set. Don't dump all the complexity at once: **give them a map and let them navigate.**

Applied to CLAUDE.md: as the file grows, move parts out into files that aren't immediately visible
to the LLM, and link them from what *is* visible. The always-loaded file stays a map; the detail
lives one hop away.

> [!NOTE] This recurs all course long
> Progressive disclosure comes up "again and again" — in software architecture and codebase design
> too. The next sessions apply it specifically to **steering**, which is where
> [agent skills](/day-2-steering/agent-skills.md) come in as the built-in mechanism for it.
