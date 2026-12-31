---
title: Save an agent's conversation right before each model request, where every tool call has its result
tags: [agent-design, reliability, llm, tool-calling]
added: 2026-12-31
sources:
  - https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls
---

## Fact

A conversation that ends in a tool call without its result cannot be continued:
the provider refuses it ("tool_use ids were found without tool_result blocks").
Right before a request to the model, all calls are settled. A snapshot taken
there can be sent as it is after a crash, an outage or a deploy, days later too.

## Why it matters

Saving after each answer looks natural and catches the one state that is
broken. Saving only at the end of a run loses an hour of paid work to one
dropped connection.

## How to apply

- Save in the hook that runs before the request, and write what the last step
  cost in the same transaction, so that a budget survives a crash as well.
- A crash costs one step at most, but tools of that step can run again. Actions
  outside need [their own protection](use-up-an-approval-before-the-action-runs.md).
- Test it with a kill between a tool call and the next request, then a new
  process, and compare what the model is sent.
