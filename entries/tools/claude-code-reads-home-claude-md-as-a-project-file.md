---
title: Claude Code started anywhere under the home folder reads ~/.claude/CLAUDE.md, even with user settings left out
tags: [claude-code, agent-sdk, claude-md, context, cost]
added: 2026-12-24
updated: 2026-12-25
sources:
  - https://code.claude.com/docs/en/memory
  - https://github.com/anthropics/claude-code/issues/120279
---

## Fact

Claude Code loads the instructions of the working folder and of every folder
above it. The home folder is one of those, and its `.claude/CLAUDE.md` counts
as that folder's project file. So leaving `"user"` out of the Agent SDK's
`settingSources` does not keep your personal instructions out of a session
whose folder is anywhere under your home. The project's auto memory
(`MEMORY.md`) is loaded as well.

## Why it matters

Runs meant to be neutral (a benchmark, a comparison of models, a product's
own agent) follow one person's habits, and pay for them in every request:
14,000 tokens in one case, a quarter of the bill. It looks like the model's
own style, since nothing in the transcript says where it came from.

## How to apply

- Ask the session itself: `query.getContextUsage()` lists `memoryFiles` with
  path, type and tokens. There `~/.claude/CLAUDE.md` shows up as type
  `Project`, not `User`. From a shell, `claude -p "/context"` lists the same
  files without a model call.
- Do not test this in a session's own scratchpad: Claude Code loads no
  instruction files from there (2.1.355), so nothing ever shows up. Other
  temporary folders are fine.
- Keep them out with the settings
  `"claudeMdExcludes": ["/absolute/home/.claude/CLAUDE.md"]` and
  `"autoMemoryEnabled": false`. To be thorough, list `CLAUDE.md`,
  `CLAUDE.local.md`, `AGENTS.md` and `.claude/rules/**` for the home folder
  and every folder above the project.
- An exact path works as it is. In an entry with a wildcard, a folder name
  such as `Work (old)` is read as part of the pattern, and a backslash does
  not escape it (2.1.337 to 2.1.358): the entry matches nothing, without an
  error. Put each such character in square brackets, `Work [(]old[)]`, or `?`
  in its place.
- Or put the working folders outside the home folder.
