# Steering An Agent With The AGENTS.md File — Day 2 Steering (Problem + Solution)

Source: AI Hero, *AI Coding for Real Engineers* (Cohort 004), Day 2 Steering.
Lesson: "Steering An Agent With The Agents MD File" (Problem + Solution; page text + 2:19 transcript).

## Commits referenced
- `04.01.01` — Start the lesson with CLAUDE.md from the AGENTS.md lesson in place
- `04.02.01` — See my solution — lesson bookmarks and updated CLAUDE.md built
- Setup: `pnpm reset 04.01.01 + pnpm cherry-pick 04.01.01`, then `pnpm reset 04.02.01 + pnpm cherry-pick 04.02.01`

## The exercise

You know what CLAUDE.md files are. Now put one to work. Build a **bookmarks feature for lessons**.
The codebase has patterns baked in you probably *don't* want Claude to replicate — specifically,
**functions with multiple parameters of the same type use positional parameters instead of object
parameters**. That's easy to get wrong: you could swap `userId` and `postId` and it would still
compile. Your job: steer Claude away from this pattern using your CLAUDE.md file.

## Steps To Complete

### Understand the Bookmarks Feature
- Read the provided `plan.md`: a simple bookmarks feature where students bookmark lessons inline.
  Bookmarks are **private to each student, persist until manually removed, and are inline only**
  (no dedicated bookmarks page). Note the files to create/modify.

### Run Claude Code Against the Plan
- Open a new Claude Code session.
- Copy the entire `plan.md` and paste it into Claude Code.
- Watch the code it generates: positional parameters, or object parameters?

### Add Your First Steering Rule to CLAUDE.md
Create/update CLAUDE.md with the rule about function parameters:

> When you have a function with more than one parameter with the same type, use an object parameter
> instead of positional parameters:
>
> ```ts
> // BAD
> const addUserToPost = (userId: string, postId: string) => {};
>
> // GOOD
> const addUserToPost = (opts: { userId: string; postId: string }) => {};
> ```

### Test the Steering
- Use the **`/memory`** command to inject this rule into Claude's active context. This updates both
  your CLAUDE.md file **and** Claude's immediate context, so you won't need to restart the session.
- Ask Claude to regenerate or continue the feature. Watch whether the new code follows the object
  parameter pattern. If it does, the steering worked.

### Find One More Anti-Pattern (Optional)
Look through the codebase and find one more pattern to steer against. Ideas:
- `any` types in TypeScript — the codebase has some; guide Claude to proper types.
- More positional parameters — flag other functions using the pattern.
- Missing error handling — does code assume happy paths? Add try/catch guidance.
- Inconsistent naming — camelCase vs snake_case.

Add the second rule to CLAUDE.md, inject with `/memory`, test.

### Verify the Feature Works
- Run locally (`pnpm run dev`).
- Log in as an enrolled student, navigate to a lesson.
- Click the bookmark button in the metadata row; verify it toggles.
- Bookmarked lessons show a filled bookmark icon in the course sidebar and course detail view.
- Unbookmark; confirm the icon disappears everywhere.

> The core skill: notice a pattern the agent is using that you don't like → write a rule in CLAUDE.md
> to steer it toward better behavior → verify it worked. That's the loop.

## The real CLAUDE.md (commit `04.01.01`, verbatim — the positional→object rule)

The committed `CLAUDE.md` is 99 lines / ~18 convention rules. The headline steering rule:

```ts
// When you have a function with more than one parameter with the same type (i.e. `string`),
// use an object parameter instead of positional parameters:

// BAD
const addUserToPost = (userId: string, postId: string) => {};

// GOOD
const addUserToPost = (opts: { userId: string; postId: string }) => {};
```

Other rules in the same file (each steers toward a convention / away from a codebase anti-pattern):
services (`*Service.ts`) need `.test.ts`; use `~/*` import alias (no `../../`); DB ids are
`integer().primaryKey({ autoIncrement: true })` (no UUIDs); timestamps are ISO strings in `text`
columns; React Router v7 file-based routing, no business logic in routes (call services); use
`parseFormData(formData, zodSchema)` from `~/lib/validation`; Zod discriminated unions on an `intent`
field for multi-submission actions; cookie auth via `getCurrentUserId(request)`; SQLite booleans via
`mode: "boolean"`; vitest mock-the-db pattern; **don't use `any`**; soft deletes via nullable
`text("deleted_at")`; `cn()` for tailwind classes; shadcn in `app/components/ui/`; prices in cents
via `formatPrice()`; tagged results `{ ok: true } | { ok: false, error }`; SQLite + Drizzle + WAL.

## The solution — bookmarks (commit `04.02.01`) — steering succeeded

Files: `app/db/schema.ts` (+13), `app/services/bookmarkService.ts` (+66) + `.test.ts` (+230),
`app/routes/courses.$slug.lessons.$lessonId.tsx` (+74), `app/routes/courses.$slug.tsx` (sidebar/detail
icons), migration `0005`, seed.

- **Schema** — `lesson_bookmarks` table: `id`, `userId` → `users`, `lessonId` → `lessons`,
  `createdAt` (ISO string). (Hard delete on un-bookmark — not soft delete.)
- **Service** — `toggleBookmark(opts: { userId, lessonId })`, `isLessonBookmarked(opts: {...})`,
  `getBookmarkedLessonIds(opts: {...})`. **All use object parameters** — the CLAUDE.md steering rule
  won over the positional-heavy codebase.

## Video Transcript (2:19)

00:00 Alright, so we've learned what an agents.md file is, but let's now use it to steer Claude code
to build some features. To save you a bit of time, I've put together a plan that you are going to
implement. In other words, I've gone into plan mode and I've put together a bookmarks feature.
Bookmarks are private to each student, they persist until manually removed and are inline only. So
there's no dedicated bookmarks page.

00:20 I'll make this available to you below so that you can copy and paste this directly into Claude
as I'll be doing in a second. Now we mentioned last time that Claude.md can be used to steer the
agent. But what particular patterns do we want to steer it towards or against? Well, I've added
something to my claude.md that is something that I really hate to see from AI agents. It says here,
when you have a function with more than one parameter with the same type, use an object parameter
instead of positional parameters.

00:46 In other words this first one up here is the bad version where we have an add user to post where
we have user ID as a string and then post ID as a string. It is very very easy to call this function
with user ID and post ID switched. And so in my opinion it's much better to have an object as the
parameter, so you need to pass an object instead of positional parameters, because then you
specifically need to name which one is the user ID and which one is the post ID. When I was building
this dummy repo, I put in lots and lots of these positional parameters in here. So now in this
exercise, there's going to be a funny conflict because the code base is gonna be doing mostly this,
but we're telling the agent to do mostly the new good one.

01:27 This means that during its explore phase, it's probably going to see a lot of this, but its
Claude.md file will be telling it to do something different. So let's see which one wins. So to set
this up I'm going to open up a new Claude session here. I'm going to grab my plan here and I'm going
to copy and paste it and then just go and paste it directly into Claude code here. And it's now
kicking off as it will be for you.

01:51 I would like you to sit back and observe what you see from Claude code here. Is it obeying the
Claude.md file or is it obeying the stuff that's in the code base? And while this goes on, see if you
notice any patterns in the code that it creates that you would like to steer against in the Claude.md.
We're really developing an instinct for how to steer the LLM, even if as we discussed the Claude.md
file is maybe not a perfect place to do the steering. So best of luck, follow the steps below if you
get stuck and I will see you in the solution.
