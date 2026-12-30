---
title: Claude Code has five separate limits on a silent model server, and any one left on aborts a slow local model
tags: [claude-code, agent-sdk, local-inference, timeout, streaming]
added: 2026-12-24
updated: 2026-12-30
sources:
  - https://code.claude.com/docs/en/env-vars
  - https://code.claude.com/docs/en/network-config
---

## Fact

Behind `ANTHROPIC_BASE_URL`, four limits run side by side on one request, and
a fifth on subagents. Turning off the one an error message points to only
uncovers the next. Tested in 2.1.337 against a server that stays silent, with
one left on at a time: each of the four ended the request, five minutes after
the last byte (the first after ten). With all five off, 2.1.358 sat through 20
minutes of silence before an answer, and eleven within one and in a subagent.

| Variable | Value that turns it off |
|---|---|
| `API_TIMEOUT_MS` | `0` |
| `API_FORCE_IDLE_TIMEOUT` | `0` |
| `CLAUDE_ENABLE_STREAM_WATCHDOG` | `0` |
| `CLAUDE_ENABLE_BYTE_WATCHDOG` | `0` |
| `CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS` | a large number, such as a day (default ten minutes, for subagents) |

## Why it matters

A local model is silent for minutes while it reads a long prompt, and Ollama
sends a tool call only once it is whole. Claude Code then drops the request
and sends it again, without streaming, so a slow model works for ten minutes
and more on answers nobody receives. A stalled subagent comes back as
`[Request interrupted by user for tool use]`, though no user did anything.

## How to apply

- Set all five for a server of your own. Leave them alone for a hosted one,
  where such a silence does mean a dead connection.
- Keep a way to stop by hand, since a server that hangs is no longer noticed.
- Your own client has the same problem in Node's `fetch`
  ([that entry](../practices/node-fetch-drops-a-silent-response.md)).
