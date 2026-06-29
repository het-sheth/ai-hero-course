# ai-hero-course

My cohort exercise-project workspace for Matt Pocock's
[**AI Coding for Real Engineers**](https://www.aihero.dev/cohorts/ai-coding-for-real-engineers-with-claude-code-2026-04)
cohort (004, June 2026).

## What's here

| Path | What it is |
| --- | --- |
| `cohort-004-project/` | The forked exercise repo (gitignored here — it's its own repo). |
| `docs/` | Design notes for this workspace. |

## The exercise repo

`cohort-004-project/` is a fork of
[`ai-hero-dev/cohort-004-project`](https://github.com/ai-hero-dev/cohort-004-project)
(`origin` → my fork, `upstream` → course org). Course exercise workflow:

```bash
cd cohort-004-project
pnpm install
pnpm db:migrate && pnpm db:seed
pnpm dev          # http://localhost:5173
# pull/reset/cherry-pick exercises via the ai-hero-cli scripts in package.json
```
