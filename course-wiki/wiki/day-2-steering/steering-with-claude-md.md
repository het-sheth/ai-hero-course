---
title: Steering An Agent With The AGENTS.md File
status: learning
created: 2026-06-15T00:00:00.000Z
desc: >-
  The steering loop: notice an anti-pattern → write a CLAUDE.md rule → /memory
  inject → verify. Tested by building bookmarks against a positional-param-heavy
  codebase.
tags:
  - claude-code
  - steering
  - agents-md
  - workflow
sources:
  - >-
    https://www.aihero.dev/cohorts/ai-coding-for-real-engineers-with-claude-code-2026-04
  - raw/day-2-steering/steering-with-claude-md.md
related:
  - /day-2-steering/agents-md-files.md
  - /day-2-steering/progressive-disclosure.md
  - /day-1-fundamentals/build-a-feature.md
  - /day-1-fundamentals/codebase-exploration.md
first_seen: log/2026-06-15
first_seen_label: 2026-06-15 · Day 2 Steering
order: 2
type: concept
description: >-
  Putting CLAUDE.md to work: build a lesson-bookmarks feature while steering
  Claude away from the codebase's positional-parameter habit toward object
  parameters. The loop — notice → rule → /memory inject → verify — and the
  /memory command that updates the file and live context without a restart.
timestamp: 2026-06-15T00:00:00.000Z
---

The hands-on follow-up to [What Is An AGENTS.md File](/day-2-steering/agents-md-files.md): now you
*use* one to steer. The exercise builds a lesson-bookmarks feature, but the real lesson is **the
steering loop**.

## The core loop

> [!IMPORTANT] The skill you're practising
> **Notice** a pattern the agent uses that you don't like → **write a rule** in CLAUDE.md to steer it
> toward better behaviour → **verify** it worked. That's the whole loop.

## The deliberate conflict

The feature: a **bookmarks** system — private to each student, persists until manually removed,
**inline only** (no dedicated bookmarks page). Matt pre-built a `plan.md`; you paste it into a fresh
session and watch Claude implement it.

The trap is baked into the codebase: **functions with multiple same-type parameters use positional
parameters**, which is easy to miscall —

```ts
// BAD — swap the two args and it still compiles
const addUserToPost = (userId: string, postId: string) => {};

// GOOD — caller must name each field
const addUserToPost = (opts: { userId: string; postId: string }) => {};
```

So there's a **deliberate fight**: during its [explore phase](/day-1-fundamentals/codebase-exploration.md)
Claude sees positional params *everywhere*, but your CLAUDE.md tells it the opposite. **Which wins —
the codebase's gravity, or the steering rule?**

## The `/memory` command

> [!TIP] Inject a rule without restarting
> After adding the rule, run **`/memory`** — it updates **both** your CLAUDE.md file **and** Claude's
> active context in the current session. No restart needed; the rule takes effect immediately, then
> you ask Claude to continue and watch whether the new code obeys it.

## Optional: a second anti-pattern

Go deeper — find one more pattern to steer against, add a rule, `/memory`, test:

- `any` types in TypeScript (the codebase has some) → guide toward proper types.
- More positional parameters elsewhere → flag them.
- Missing error handling / happy-path assumptions → add try/catch guidance.
- Inconsistent naming (camelCase vs snake_case).

## Verify the feature

`pnpm run dev` → log in as an enrolled student → click the bookmark button in the lesson metadata
row (toggles) → confirm a **filled bookmark icon** in the course sidebar and detail view →
un-bookmark and confirm it disappears everywhere.

## Did the steering win? (Matt's solution, commit `04.02.01`)

**Yes.** The bookmark service came out using object parameters despite the positional-heavy codebase:

```ts
toggleBookmark(opts: { userId: number; lessonId: number })
isLessonBookmarked(opts: { userId; lessonId })
getBookmarkedLessonIds(opts: { userId })
```

Schema: a `lesson_bookmarks` table (`id`, `userId` → users, `lessonId` → lessons, `createdAt` ISO
string); toggle wired into the lesson route's metadata row; filled-icon state in
`courses.$slug.tsx` (sidebar + detail). The CLAUDE.md rule beat the codebase's gravity.

> [!NOTE] A wrinkle worth noticing
> Matt's committed `CLAUDE.md` is ~99 lines / ~18 rules (services need tests, `~/*` imports, integer
> PKs, ISO timestamps, no `any`, soft deletes, etc.) — each a specific steer toward a convention.
> That's a lot heavier than the *"keep it tiny"* minimum from
> [the previous lesson](/day-2-steering/agents-md-files.md). The tension is real: every rule is
> useful here, but every rule also loads on every request. The eventual resolution is
> [progressive disclosure](/day-2-steering/progressive-disclosure.md) — keep the always-on file lean
> and push domain rules behind pointers.
