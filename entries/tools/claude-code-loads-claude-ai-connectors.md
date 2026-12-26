---
title: Claude Code and the Agent SDK load the login's claude.ai connectors into every session, one of them added by Anthropic
tags: [claude-code, agent-sdk, mcp, context, isolation]
added: 2026-12-25
updated: 2026-12-27
sources:
  - https://code.claude.com/docs/en/mcp
  - https://code.claude.com/docs/en/env-vars
---

## Fact

With a Claude login, Claude Code fetches the connectors of that claude.ai
account and starts each session with them, Agent SDK sessions included.
Leaving the user's settings out (`settingSources` without `"user"`) does not
stop it, since they come from the account and not from a file. Accounts can
have one that nobody added: *Claude Docs*, which Anthropic provides.

## Why it matters

A session meant to be neutral (a benchmark, a product's own agent) gets
instructions and tools for unrelated services: some 700 tokens of how to write
documents, in a run that was to edit code. With a permission mode that asks
nothing, the model can also act on the account through them. Nothing in the
session's own configuration shows where they came from.

## How to apply

- Turn them off with the setting `"disableClaudeAiConnectors": true`, or with
  `ENABLE_CLAUDEAI_MCP_SERVERS=false` in the environment. Both work in
  2.1.358.
- Check it without a model call, in the session's folder and environment:
  `claude mcp list` names connectors as `claude.ai <name>`.
- Do not rely on an SDK session's `init` message to show them: they connect
  in the background, so its `mcp_servers` can be empty and the tools come
  later. Ask `query.mcpServerStatus()` after the first answer.
- The login also brings built-in tools that act beyond the session. In 2.1.358
  these are `RemoteTrigger`, `PushNotification`, `SavePlugin`, `SendToProject`,
  `SendToProjectContext` and `ListAgents`. List them in `disallowedTools`, and
  turn off the skills that explain them
  (`"skillOverrides": {"schedule": "off", "send-to-project": "off"}`).
