# Using Skills For Steering | Day 2 Steering

> Source: AI Coding for Real Engineers (Cohort 004), Day 2 · Steering — "Using Skills For Steering"
> (Problem + Solution). Solution artifacts captured verbatim from the cohort repo
> (`ai-hero-dev/cohort-004-project`, branch `live-run-through`) at commits `04.05.01` and `04.05.02`.
> Immutable capture. Do not rewrite.

## Commits

- **04.05.01** — Start here: added the `/write-a-skill` skill to the repo.
- **04.05.02** — Matt's solution: `/coding-standards` skill added.

## Problem (exercise page)

You now understand what skills are and how they work. The best way to learn how to write a skill?
Use a skill to write a skill.

We're going to take the coding standards currently scattered throughout CLAUDE.md and reorganize
them into a proper skill. Right now, every request to your agent includes all hundred-plus lines
from that file. That's wasteful context.

A coding standards skill would let you make these guidelines available when needed, without bloating
every single request.

### Steps To Complete

- Open your agent and activate the `/write-a-skill` skill. This skill will guide you through
  building your new coding standards skill.
- Write a detailed description of what you want to create. Your description should explain:
  - You want to extract all the coding standards from CLAUDE.md
  - You want to organize them into progressively disclosed sections
  - Different parts of the coding standards should be easy for the LLM to find
  - The standards shouldn't be pushed into the context by default (they should only load when needed)
- Have a conversation with the agent to develop your skill. The conversation here is crucial. This
  is where you'll develop your ability to produce high-quality skills. Ask clarifying questions.
  Iterate on the structure. Think about how the LLM will actually use these standards.
- Review the generated skill in the solution. Once you're done, compare your approach with the
  provided solution to see what patterns work well.
- Delete the coding standards from CLAUDE.md. After creating your skill, you can remove the
  redundant content and leave just a reference to your new skill.

### Video Transcript

00:00 Now that we understand what skills are, let's actually go and write our own. Now of course,
what's the best way to learn how to write a skill? It's to use a skill to write a skill. So I've
provided a writer skill skill with which we are going to write a skill. And the skill we're going to
be writing is going to be to take this Claude.md file just inside here with a bunch of different
coding standards inside this and try to organize this in a slightly more sensible way.

00:27 Putting everything in Claude.md is not very optimal because it means that every single one of
these, all of this hundred and something lines, will be included on every request that we send the
model. And so what I prefer to do is to write a skill to encapsulate this in a coding standard
skill. This will allow us to wrap our coding standards up in a way where it's available if the LLM
needs it, but we're not actively pushing it to the context, which can be pretty wasteful. So what I
recommend you do is follow this process. We're going to open up Claude and we're going to use the
write a skill skill inside here.

01:00 We're then going to write a detailed description of what we want. And what we want is to take
all of these entries in Claw.md and find a way to kind of make them more progressively disclosed. In
other words have sections for various parts of the coding standards, organize it in a way where it's
easy for the other link to find information, but we're not going to actively push it into the
context. Once we've done this, we should end up with a really nicely organized setup. And we should
be able to delete the stuff that's in claw.md and maybe just leave a reference to the skill.

01:31 I'm going to leave this description up to you and the conversation that you have with the agent
here is going to be really important for developing your ability to produce skills but of course
you'll see what I say in the solution. So best of luck and I will see you

---

## SOLUTION ARTIFACT — 04.05.01: `/write-a-skill` SKILL.md (the skill used to write skills)

```md
# Writing Skills

## Process

1. **Gather requirements** - ask user about:
   - What task/domain does the skill cover?
   - What specific use cases should it handle?
   - Does it need executable scripts or just instructions?
   - Any reference materials to include?

2. **Draft the skill** - create:
   - SKILL.md with concise instructions
   - Additional reference files if content exceeds 500 lines
   - Utility scripts if deterministic operations needed

3. **Review with user** - present draft and ask:
   - Does this cover your use cases?
   - Anything missing or unclear?
   - Should any section be more/less detailed?

## Skill Structure

skill-name/
├── SKILL.md           # Main instructions (required)
├── REFERENCE.md       # Detailed docs (if needed)
├── EXAMPLES.md        # Usage examples (if needed)
└── scripts/           # Utility scripts (if needed)
    └── helper.js

## Description Requirements

The description is **the only thing your agent sees** when deciding which skill to load. It's
surfaced in the system prompt alongside all other installed skills.

**Goal**: Give your agent just enough info to know: (1) what capability this skill provides,
(2) when/why to trigger it (specific keywords, contexts, file types).

**Format**: Max 1024 chars · third person · first sentence = what it does · second sentence =
"Use when [specific triggers]".

Good: "Extract text and tables from PDF files, fill forms, merge documents. Use when working with
PDF files or when user mentions PDFs, forms, or document extraction."
Bad: "Helps with documents."

## When to Add Scripts
Add utility scripts when the operation is deterministic, the same code would be generated
repeatedly, or errors need explicit handling. Scripts save tokens and improve reliability.

## When to Split Files
Split when SKILL.md exceeds 100 lines, content has distinct domains, or advanced features are
rarely needed.

## Review Checklist
- [ ] Description includes triggers ("Use when...")
- [ ] SKILL.md under 100 lines
- [ ] No time-sensitive info
- [ ] Consistent terminology
- [ ] Concrete examples included
- [ ] References one level deep
```

## SOLUTION ARTIFACT — 04.05.02: `/coding-standards` skill (hub + 5 references)

### SKILL.md (hub — only this is disclosed by default)

```md
---
name: coding-standards
description: Project coding standards for this codebase. Use whenever writing or reviewing code in this repo, conducting a code review, or implementing any feature.
---

# Coding standards

Load the reference file(s) that match the area you're touching. For reviews or anything spanning
the stack, load all five.

## References
- typescript.md — function signatures, `any`, import aliases
- database.md — schema conventions: ids, timestamps, booleans, soft deletes, prices, db instance
- services-and-testing.md — service result pattern, vitest setup, db mocking
- routes-and-forms.md — React Router v7 routes, form validation, discriminated unions, auth
- frontend-and-ui.md — `cn()`, shadcn layout, `formatPrice`

## When to use
- Before writing new code: load the reference matching the layer you're in.
- During review: load all references and check the diff against each.
- When the user asks about "coding standards", "conventions", "the rules", or how something should
  be done in this repo.
```

### The five reference files (each loaded only on demand)

- **typescript.md** — object params for same-typed args (BAD positional vs GOOD object); no `any`
  (check Drizzle schema / `typeof`); `~/*` import alias, no relative imports.
- **database.md** — SQLite via better-sqlite3 + Drizzle, db instance in `app/db/index.ts` (WAL + FK);
  ids = `integer().primaryKey({ autoIncrement: true })` (no UUIDs); timestamps = ISO strings in
  `text` via `$defaultFn`; booleans = `integer(..., { mode: "boolean" })`; soft deletes =
  nullable `text("deleted_at")` (see `lessonComments`); prices in cents, display via `formatPrice()`.
- **services-and-testing.md** — services (`*Service.ts`) need `.test.ts`; tagged result pattern
  `{ ok: true, ... } | { ok: false, error: string }` (see `couponService`); vitest with globals,
  `vi.mock("~/db", ...)` MUST precede the import of the service under test; `createTestDb()` +
  `seedBaseData()` from `~/test/setup` in `beforeEach`.
- **routes-and-forms.md** — React Router v7 file-based routing in `app/routes/`, no business logic
  in routes (call services); validation via `parseFormData`/`parseParams`/`parseJsonBody` from
  `~/lib/validation`; multiple intents → Zod `discriminatedUnion("intent", …)`; cookie auth via
  `~/lib/session`, `getCurrentUserId(request)` → `number | null`, redirect `/login` if null.
- **frontend-and-ui.md** — `cn()` from `~/lib/utils` (clsx + tailwind-merge); shadcn in
  `app/components/ui/`, custom in `app/components/` (no deeper nesting); prices via `formatPrice()`.

### What happened to CLAUDE.md (04.05.02 diff)

CLAUDE.md went from **99 lines** (a flat list of ~18 rules separated by `---`) down to **5 lines** —
a pointer:

```md
# Coding standards

All coding standards for this project live in the `coding-standards` skill at
`.claude/skills/coding-standards/`.

**Load that skill** before writing code, reviewing changes, or answering questions about conventions.
```
