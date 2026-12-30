---
title: Claude Code's maxTurns cuts the model off without a word; a PostToolBatch hook can warn it a few requests before
tags: [claude-code, agent-sdk, hooks, agent-design]
added: 2026-12-31
sources:
  - https://code.claude.com/docs/en/hooks#posttoolbatch
---

## Fact

`maxTurns` ends a turn after that many model requests, and the model never
hears of the limit. Its last request is one more tool call, and there is no
summary: 3 times out of 3 with Haiku 5.5, on a task one or two requests longer
than the limit. A `PostToolBatch` hook runs once after all the
tools of an answer and before the next request, and the `additionalContext`
that it returns is in that request. Told at five and at one left, the same
model ended in a summary 3 times out of 3, and said what it had not tested.

## Why it matters

The end of a turn is what people read. Without one, nobody says which tests
were not run, or that a fix is half done. A larger limit only moves the cut.

## How to apply

- Count the answers of the main conversation yourself: distinct ids of
  `assistant` messages whose `parent_tool_use_id` is null. The result's
  `num_turns` counts something else (41 for 26 requests).
- Return nothing when the hook's input has an `agent_id`: a subagent's tools
  ran, and
  [the limit does not reach it](claude-agent-sdk-max-turns-skips-subagents.md).
- Say how many requests are left and what is still unchecked. Before the last
  one: no more tools, a summary.
- If nothing is written yet, ask for all of the changes in one answer. *First
  say what you have learned, then take the first step* made one turn in three
  write a single file with each answer until no request was left.
- The SDK hands you the results before it calls the hook, but by another way.
  Wait until you have seen the ids in `tool_calls` before you judge the state.
- The words arrive as a `system` message in the middle of the conversation.
  Some chat templates of local models
  [skip those](claude-code-on-a-local-model-loses-the-task-silently.md). Test
  with a secret word.
