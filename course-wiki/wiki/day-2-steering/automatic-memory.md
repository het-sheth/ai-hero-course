---
title: Automatic Memory
status: learning
created: 2026-06-15T00:00:00.000Z
desc: >-
  Claude's /memory function lets it steer itself over time by writing its own
  MEMORY.md — loaded alongside CLAUDE.md. Powerful, but prune it: stale memory
  is the real risk.
tags:
  - claude-code
  - steering
  - memory
  - context-engineering
sources:
  - >-
    https://www.aihero.dev/cohorts/ai-coding-for-real-engineers-with-claude-code-2026-04
  - raw/day-2-steering/automatic-memory.md
related:
  - /day-2-steering/agents-md-files.md
  - /day-2-steering/steering-with-claude-md.md
  - /day-2-steering/skills-for-steering.md
first_seen: log/2026-06-15
first_seen_label: 2026-06-15 · Day 2 Steering
order: 6
type: concept
description: >-
  Claude's automatic memory function lets the agent steer itself over time: via
  /memory it surfaces three memory types, including an auto-generated MEMORY.md
  it writes for itself and loads alongside CLAUDE.md. It's new — treat it
  cautiously and prune it every couple of weeks, because the real danger is
  memory drifting out of sync with the actual repo.
timestamp: 2026-06-15T00:00:00.000Z
---

The last Day 2 lesson closes the steering loop from the other direction: until now *you've* steered
the agent ([CLAUDE.md](/day-2-steering/agents-md-files.md), the
[steering loop](/day-2-steering/steering-with-claude-md.md),
[skills](/day-2-steering/skills-for-steering.md)). **Automatic memory lets Claude steer *itself*
over time** — it shipped relatively recently at recording.

## Finding it: the `/memory` command

Run a fresh Claude Code instance and use **`/memory`** — it surfaces **three** types of memory:

| Memory type | What it is |
| --- | --- |
| **User memory** | Your user-scoped CLAUDE.md |
| **Project memory** | The CLAUDE.md checked in locally to the repo |
| **OpenAutoMemory** | A folder Claude generates **automatically** |

The first two you write; the third Claude writes for itself.

## What Claude writes for itself

The auto-memory folder is **empty on many projects** — Claude only populates it where it's been
working extensively. On a longer-running project it surfaces a **`MEMORY.md`** of its own steering
notes, e.g.:

```md title="MEMORY.md (auto-generated example)"
# Project Memory

## Effect ecosystem dependency management
- When installing new `@effect/*` packages, use `npm install --force` instead of
  `--legacy-peer-deps`. The `--legacy-peer-deps` flag corrupts the lockfile by removing existing
  `@effect/*` peer dependencies (e.g. `@effect/rpc`, `@effect/sql`, `@effect/experimental`).

## Testing patterns
- Tests use `@effect/vitest` with `it.effect()` for Effect-based tests.
- DB tests use PGlite with drizzle-kit/api `pushSchema` for schema setup.
```

> [!IMPORTANT] It loads automatically
> This `MEMORY.md` is put **into the context alongside your CLAUDE.md** automatically — so whatever
> Claude writes here steers every future session, the same as a rule you'd write by hand.

## Trust it cautiously — and prune

It's still new, so take a cautious approach and **check the file every so often** so it isn't
accumulating weird cruft. In the lesson Matt deletes several entries from his own auto-memory:

- The **`vi.mock` is hoisted** hint — the LLM can probably figure that out itself.
- **DB tests use PGlite** — same; not worth a standing rule.
- **`pushSchema`** — already **deprecated** in his repo, so the reference is now wrong.
- **`@effect/platform`** notes — he's about to migrate off it anyway.

> [!WARNING] The real danger: memory going stale
> "The worst thing that could happen is the memory file goes out of date with the actual state of
> your repo." That's the standing worry with *any* memory-style system — auto-written rules can end
> up **conflicting with what you actually want** the LLM to do. **Every couple of weeks, read
> `MEMORY.md` and remove anything no longer relevant.**

## How it fits the steering arc

Auto-memory is steering that writes itself — and therefore inherits the exact failure modes Day 2
warned about: [sediment](/day-1-fundamentals/compaction.md) and stale, mostly-irrelevant rules
loaded on every request. The same discipline applies as for a hand-written
[CLAUDE.md](/day-2-steering/agents-md-files.md): keep it lean, keep it current, delete what no longer
earns its place in the context budget.
