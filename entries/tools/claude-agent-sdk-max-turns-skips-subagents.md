---
title: The Claude Agent SDK's maxTurns does not reach subagents, so one of them can run on without end
tags: [claude-code, agent-sdk, agents, limits]
added: 2026-12-28
sources:
  - https://code.claude.com/docs/en/agent-sdk/agent-loop
  - https://code.claude.com/docs/en/agent-sdk/subagents
---

## Fact

`maxTurns` counts the model requests of the main conversation only. With
`maxTurns: 4`, a `general-purpose` subagent made 67 requests and was still
going (SDK 0.3.358, on a mock model that calls a tool in every answer). The
documentation says that the budget cap covers subagents, and does not say that
the cap on turns leaves them out.

## Why it matters

The cap is there to stop a run that never ends, and a subagent is a likely
place for one. `maxBudgetUsd` does hold for subagents, but it counts a local
model at a hosted model's price: a run that cost nothing came to $4.68.

## How to apply

- Agents you define take a `maxTurns` of their own, in the `agents` option or
  the file's frontmatter. At the limit the subagent ends, and the main
  conversation goes on with its output, marked as partial.
- The built-in agents have none. Defining an agent under the same name with a
  limit works, but your `prompt` then replaces theirs.
- To hold any subagent as it is, count for yourself: `system` / `task_started`
  gives a `task_id` and the `tool_use_id` of the call. Count the different
  `message.id`s of assistant messages whose `parent_tool_use_id` is that id,
  and call `query.stopTask(task_id)` at the limit. Only the subagent ends.
- In the main conversation, the summaries that compaction makes do not count,
  and with streaming input each new message starts the count again.
