---
title: The Claude Agent SDK's spawnClaudeCodeProcess option lets you log its whole protocol with Claude Code
tags: [claude-code, agent-sdk, debugging, agents]
added: 2026-12-08
sources:
  - https://code.claude.com/docs/en/agent-sdk/typescript
---

## Fact

`query()` runs Claude Code as a child process and talks to it in
newline-delimited JSON over stdin and stdout. The `spawnClaudeCodeProcess`
option, documented for running Claude Code in containers, also lets you start
the process yourself and copy both streams, which shows every message the
SDK's async iterator hides: `control_request` / `initialize` (with the hooks to
call back), `system` / `init`, `assistant`, `user` (tool results), `result`,
and the round trips the CLI starts, such as `can_use_tool` and
`hook_callback`, each answered by a `control_response`.

## Why it matters

Permission prompts, hooks and context queries are separate request/response
exchanges. When a tool is denied, a hook never fires or a turn stalls, the
message stream alone does not say which side is waiting.

## How to apply

- Spawn with `child_process.spawn(options.command, options.args, {cwd, env,
  signal})` and return an object with `stdin`, `stdout`, `kill`, `killed`,
  `exitCode` and `on`/`once`/`off`.
- Pass the bytes through unchanged; parse a copy line by line, buffering
  partial lines.
- Count `stream_event` lines (one per streamed chunk with
  `includePartialMessages`) instead of logging them, and skip `keep_alive`.
- Each SDK-side hook costs one `hook_callback` round trip per matching event.
