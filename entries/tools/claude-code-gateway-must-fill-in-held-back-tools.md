---
title: A gateway that puts another API behind Claude Code must itself fill in the tools that Claude Code holds back
tags: [claude-code, agent-sdk, gateway, tool-calling, openai-api]
added: 2027-01-01
sources:
  - https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
---

## Fact

Claude Code (2.1.358) sends 11 of its tools whole. Of the others, such as
WebFetch, the model gets only the names, and asks for one with `ToolSearch`.
The result of that call is a `tool_reference` block: a name, and no definition.
From then on the tool is in `tools`, marked `defer_loading: true`. To put the
two together is the work of Anthropic's API.

## Why it matters

A gateway that translates only text, `tool_use` and `tool_result` loses the
reference: the model has searched, and gets an empty result. One that passes on
all of `tools` shows the model a `DeferredToolPlaceholder`, which is no tool.
Nothing fails until a task needs such a tool, so a short test looks fine.

## How to apply

- Pass on a tool with `defer_loading` only when a `tool_reference` in the
  history names it. For the reference, write a sentence: "WebFetch is now among
  your tools."
- Keep the system messages in the middle, which name the tools to search for.
  Where the API allows one only at the start, put later ones into a user
  message.
- Take WebSearch out (`disallowedTools`): it runs on Anthropic's servers.
- Test with a task that needs WebFetch.
- It is worth the work: the first request had 50 KB, and 84 with every tool.
