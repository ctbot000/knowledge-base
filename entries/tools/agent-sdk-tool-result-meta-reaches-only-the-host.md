---
title: A custom tool in the Claude Agent SDK can hand data to your own interface in the result's _meta, which the model never sees
tags: [claude-code, agent-sdk, mcp, tools, ui]
added: 2026-12-30
sources:
  - https://code.claude.com/docs/en/agent-sdk/custom-tools
---

## Fact

What the handler of a `createSdkMcpServer` tool returns in `_meta` comes back
in the SDK's `user` message, as `tool_use_result._meta`, and is not sent to the
model. `structuredContent` is the wrong place for it: the model then gets that
JSON *instead of* the text in `content`. Tested with Claude Code 2.1.358.

## Why it matters

An interface wants more than the text for the model: a diff, a number of
errors, a path to link. Without `_meta` it has to parse its own prose, or keep a
table beside the stream and match calls by hand.

## How to apply

- Return `{ content: [{ type: 'text', text }], _meta: { 'your-app/display': … } }`
  and read it from the message whose `tool_use_result` has it.
- To match a call anyway, the handler's second argument has
  `_meta['claudecode/toolUseId']`. Its `signal` aborts when the user interrupts.
- Keep the text under 50,000 characters. Above that Claude Code saves it to a
  file and shows the model the first 2 KB.
- `alwaysLoad: true` on the server puts the tool in the prompt. Otherwise the
  model may have to search for it first.
