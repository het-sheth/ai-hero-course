# Day 2 · Steering

* [What Is An AGENTS.md File](/day-2-steering/agents-md-files.md) - A git-checked-in markdown file (CLAUDE.md for Claude Code) that steers agents — global, loaded every request, sometimes ignored. Keep it tiny.
* [Steering An Agent With The AGENTS.md File](/day-2-steering/steering-with-claude-md.md) - The steering loop: notice an anti-pattern → write a CLAUDE.md rule → /memory inject → verify. Built bookmarks against a positional-param-heavy codebase.
* [Progressive Disclosure](/day-2-steering/progressive-disclosure.md) - A CLAUDE.md full of team "sediment" forces narrow rules into every request. The UI/UX fix: group rules by relevance into separate files and link them from CLAUDE.md — reveal detail only when a session needs it.
* [What Are Agent Skills](/day-2-steering/agent-skills.md) - The built-in mechanism for progressive disclosure: an open, cross-agent format of folders holding instructions/scripts the agent discovers by name + description and loads on demand. Split into agent-invoked vs user-invoked via front matter.
* [Using Skills For Steering](/day-2-steering/skills-for-steering.md) - The payoff: use /write-a-skill to extract the 99-line CLAUDE.md coding standards into a /coding-standards skill — a hub + five layer-grouped references, shrinking CLAUDE.md to a 5-line pointer.
* [Automatic memory](/day-2-steering/automatic-memory.md) - Letting the agent persist facts itself.
