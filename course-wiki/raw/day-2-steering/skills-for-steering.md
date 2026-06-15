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

---

## SOLUTION WALKTHROUGH (video page — "Using Skills For Steering Solution")

### The dictation prompt Matt used

> I would like to take the instructions in CLAUDE.md and create a skill called coding-standards,
> which takes all of those disparate instructions and groups them together into different buckets.
> For instance, we have some that are more useful for the backend, some that are more useful for the
> frontend, and I want to create reference documents outside of the skill that the skill then
> references. This skill should be used whenever we reference coding standards, whenever we need to
> conduct a review, and whenever we do implementation, so this should be front and center of the
> LLM's mind. Once we've taken all of the stuff out of CLAUDE.md, we should be able to just delete
> CLAUDE.md or maybe leave a context pointer from CLAUDE.md to this skill.

### Building the skill structure

The agent grouped the rules into **five reference files** and created a concise SKILL.md that points
to them:

- database.md — All the database coding standards
- frontend-and-ui.md — Frontend and UI patterns
- routes-and-forms.md — Routes and forms handling
- services-and-testing.md — Services and testing standards
- typescript.md — TypeScript conventions

"This is much more organized. Now the agent can pull what it needs when it needs it."

### Simplifying CLAUDE.md

CLAUDE.md is now a tiny pointer focusing on the /coding-standards skill:

> Load that skill before writing code, reviewing changes, or answering questions about conventions.

The skill description itself was too large, so tighten it — from "Project coding standards for this
React Router v7 + Drizzle + SQLite codebase…" to just "Project coding standards for this codebase…".
"We don't need to list everything the description covers." Remove redundant lines like "read the
relevant reference file before producing code" — that's implied by the skill's purpose. Now the
skill is nice and short. The description will be loaded directly into the context window, which is
handy. The skill is really just a set of reference files that link out to the coding standards.

### Context Architecture

The setup is "kind of like a file system where the agent can pull more information as it needs." The
agent sees the skill description straight away; that skill description can then link to the SKILL.md
file, which can then link to the reference files. Matt calls these little links **"context pointers"**
because they point to something interesting that the agent might need for its context.

### Context Pointer In Claude Code

By adding an extra little pointer in CLAUDE.md, you get to do **double duty**: the thing in CLAUDE.md
links to the skill, as well as the skill description. This makes it more likely the skill is picked
up — it's got **two context pointers** pointing to it. Because everything is saved in reference
files, if those reference files grow, it doesn't bloat the parent's context — the agent only uses
the stuff it needs when it needs it.

### Using this skill

Recommended for any manual reviews — just say: "Review this code, use the /coding-standards skill."

### Benefits of this approach

A great way to build up documentation about what you want your codebase to look like without
drowning your CLAUDE.md file. You could even share it across an organization so everyone uses the
same coding standards and all the repos mostly look the same. The structure is:

- Organized by domain — each reference file covers a specific area
- Lightweight — the main skill description stays concise
- Reusable — share across teams and projects
- Scalable — reference files grow without bloating the parent context

---

## SOLUTION ARTIFACTS — the five reference files, VERBATIM (from `05bedb0`)

### typescript.md (verbatim)

    # TypeScript conventions

    ## Object parameters for same-typed args

    When a function has more than one parameter of the same type (e.g. multiple `string`s), use a single object parameter instead of positional parameters.

    ```ts
    // BAD
    const addUserToPost = (userId: string, postId: string) => {};

    // GOOD
    const addUserToPost = (opts: { userId: string; postId: string }) => {};
    ```

    ## No `any`

    Don't use `any`. If you're unsure of a type, check the Drizzle schema or use `typeof` inference.

    ## Import alias

    Use the `~/*` alias for anything inside `/app`. No relative imports like `../../lib/utils` — use `~/lib/utils`.

### database.md (verbatim)

    # Database & schema

    SQLite via better-sqlite3 + Drizzle. The db instance is initialized in `app/db/index.ts` with WAL mode and foreign keys enabled. Don't create new `Database` connections in service code unless you have a really good reason.

    ## IDs

    Always `integer().primaryKey({ autoIncrement: true })`. No UUIDs.

    ## Timestamps

    Stored as ISO strings in `text` columns — not unix timestamps, not integers.

    ```ts
    createdAt: text("created_at").$defaultFn(() => new Date().toISOString()),
    ```

    ## Booleans

    Integers with Drizzle's `mode: "boolean"`:

    ```ts
    pppEnabled: integer("ppp_enabled", { mode: "boolean" }),
    ```

    ## Soft deletes

    Use a nullable `text("deleted_at")` column. Don't actually delete rows. See `lessonComments` in the schema for a reference.

    ## Prices

    Stored in cents as integers. Use `formatPrice()` from `~/lib/utils` to display — it handles the "Free" case for `0`/`null`.

### services-and-testing.md (verbatim)

    # Services & testing

    ## Services need tests

    Anything named like a service (e.g. `authTokenService.ts`) must have an accompanying `.test.ts` file.

    ## Tagged result pattern

    For discriminated results from services (not validation), use:

    ```ts
    { ok: true, ... } | { ok: false, error: string }
    ```

    See `couponService` for a reference.

    ## Vitest setup

    Tests use vitest with globals. Every test file mocks the db module **before** importing the service under test:

    ```ts
    let testDb: ReturnType<typeof createTestDb>;

    vi.mock("~/db", () => ({
      get db() {
        return testDb;
      },
    }));
    ```

    In `beforeEach`, use `createTestDb()` and `seedBaseData()` from `~/test/setup`.

    The `vi.mock` call must be placed before the import of the service under test.

### routes-and-forms.md (verbatim)

    # Routes & forms

    ## React Router v7

    File-based routing. Routes live in `app/routes/`. Each file may export `loader`, `action`, `default` (component), `meta`, and `ErrorBoundary`.

    Don't put business logic directly in routes — call into services.

    ## Form / param validation

    Use these helpers from `~/lib/validation`. All return `{ success, data, errors }`.

    - `parseFormData(formData, zodSchema)` — for route `action` form submissions
    - `parseParams(params, zodSchema)` — for route params
    - `parseJsonBody(request, zodSchema)` — for JSON request bodies

    ## Multiple intents in one action

    When a route action handles multiple submissions (e.g. "mark complete" and "delete comment" buttons on the same page), use a Zod discriminated union on an `intent` field:

    ```ts
    const schema = z.discriminatedUnion("intent", [
      z.object({ intent: z.literal("mark-complete") }),
      z.object({
        intent: z.literal("delete-comment"),
        commentId: z.coerce.number(),
      }),
    ]);
    ```

    ## Auth

    Cookie-based via `~/lib/session`. In loaders and actions, use `getCurrentUserId(request)` — returns `number | null`. Redirect to `/login` if `null`.

### frontend-and-ui.md (verbatim)

    # Frontend & UI

    ## Combining tailwind classes

    Use `cn()` from `~/lib/utils` — it's clsx + tailwind-merge.

    ## Component layout

    - Shadcn components: `app/components/ui/`
    - Custom components: directly in `app/components/`

    Don't nest component folders deeper than that.

    ## Prices

    Display prices via `formatPrice()` from `~/lib/utils`. Prices are stored in cents as integers; `formatPrice` handles the "Free" case for `0`/`null`.
