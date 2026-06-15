# Automatic Memory | Day 2 Steering

> Source: AI Coding for Real Engineers (Cohort 004), Day 2 · Steering — "Automatic Memory".
> Immutable transcript/article capture. Do not rewrite.

## The Risk of Outdated Memory

So far we've been talking about skills and CLAUDE.md, but we haven't talked about Claude's automatic
memory function. This shipped relatively recently at the time of recording, and what it does is
allow Claude to steer itself over time.

## Finding Your Memory Files

We can discover this file by going into Claude Code and running a fresh instance, then using the
/memory command.

```
/memory
```

When you press return on this, you can see that there are actually three types of memory:

| Memory Type    | Description |
| -------------- | ----------- |
| User memory    | Your user CLAUDE.md |
| Project memory | Checked in locally at CLAUDE.md |
| OpenAutoMemory | Generated automatically by Claude |

(Showing the three types of memory)

## Exploring the Memory Folder

When you open the memory folder in VS Code, you might find it empty on some projects. However, on
projects where Claude Code has been working more extensively, it will surface a MEMORY.md file.

Here's what Claude might write for me in that file, on a longer-running project:

```
# Project Memory

## Effect ecosystem dependency management

- When installing new `@effect/*` packages, use `npm install --force` instead of `--legacy-peer-deps`. The `--legacy-peer-deps` flag corrupts the lockfile by removing existing `@effect/*` peer dependencies (e.g., `@effect/rpc`, `@effect/sql`, `@effect/experimental`).

## Testing patterns

- Tests use `@effect/vitest` with `it.effect()` for Effect-based tests.
- DB tests use PGlite with drizzle-kit/api `pushSchema` for schema setup.
```

This file gets put into the context alongside your CLAUDE.md file automatically.

## Should You Trust Automatic Memory?

This is still relatively new, so take a cautious approach. You should probably check on this file
every so often just to make sure it's not adding weird cruft.

For instance, in the example above, the hint about v.mock is hoisted might not be necessary. Your
LLM can probably figure that out on its own. Similarly, if pushSchema has already been deprecated in
your repo, you want to get rid of that reference. In the video above, I delete several unused
elements:

(Deleting the hint about @effect/platform)

## The Risk of Outdated Memory

The worst thing that could happen is the memory file goes out of date with the actual state of your
repo. This is the thing to always worry about when you see memory-style systems.

What to do: Every couple of weeks, check inside your MEMORY.md file and see if there's stuff that
might be conflicting with things you actually want your LLM to do. Remove anything that's no longer
relevant to your project.

## Video Transcript

00:00 So far we've been talking about skills, we've been talking about Claude.md, but we haven't
talked about Claude's automatic memory function. This shipped relatively recently at the time of
recording, and what this does is it actually allows Claude to steer itself over time. We can
discover this file by going into Claude here by just running a fresh instance and then by using the
memory command here. When we press return on this we can see that we have user memory so this is
your user claude.md. We have the project memory which is checked in locally at claude.md and then we
also have an open auto memory folder which we're going to run.

00:37 Now I've opened this in VS Code and we can see that there are actually no files in this
directory. So on this particular project Claude isn't adding any extra memory files in. However I
just ran this for a project that I actually work on for my job and on this one it did surface a
memory.md file. So we can see here for this project it has written its own steering documentation.
It's pretty arcane and specific honestly.

00:58 It has some stuff about using npm install force instead of npm legacy peer depths and then it
does have some stuff on testing patterns which appears useful. Effects use or tests use effect
vtest with it.effect, dbtest use pglight, v.mock is hoisted. So this will be put into the context
alongside your claw.md file. Now this is still relatively new, so I don't honestly know how to feel
about it yet. However, I would say that you should probably go in and check on this file every so
often, just to see that it's not adding some weird crud inside here.

01:29 For instance, I don't think my LLM needs the hint about v.mock is hoisted. I don't think it
needs this thing about dbtests use pg-light. I think it can figure that out. And actually, push
schema has already been deprecated in my repo. So I want to get rid of that.

01:43 And actually, soon we're going to be moving off effect platform node anyway. So what I'd
recommend you do is every couple of weeks maybe just check inside this memory.md file and see if
there's stuff that might be conflicting with things that you actually want your LLM to do because
the worst thing that could happen is this could just go out of date with the actual state on your
repo. Which is, by the way, the thing that I always am worried about when I see these kind of memory
style systems. There we go, that's Claude's automatic memory, how to find it and how to edit it.
Nice work and I'll see you in the next one.
