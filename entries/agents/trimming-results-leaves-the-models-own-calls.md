---
title: Trimming tool results frees nothing once an agent has written files, since its own calls fill the window
tags: [agent-design, context, llm, local-inference]
added: 2026-12-27
sources:
  - https://platform.claude.com/docs/en/build-with-claude/context-editing
---

## Fact

A `Write` carries the whole file in its arguments, and so does a script that
patches one. They stay in the conversation when old tool results are cut.
After 40 requests in a 28K window, 43,000 of the conversation's 51,500
characters were the model's own calls, and 5,100 were results. Six of the last
eight requests began with a trim, each took out a result or two, and none came
near its target: 20,000 tokens were left, where 8,500 were aimed at.

## Why it matters

The loop reports a trim each time, so it seems to work, while the agent is
stuck at the edge of its window. It shows first where windows are small and the
task is past reading.

## How to apply

- Log what the prompt is made of (calls, results, prose), not only its size.
- Let a trim shorten old calls, too: the text of a file that was written is on
  the disk, and a stub can say so. Claude's API has a switch for this in its
  context editing, `clear_tool_inputs`, off by default.
- Leave the newest calls whole, and never cut a call that has no result yet.
- See also [what a trim spares](cap-what-a-trim-spares.md).
