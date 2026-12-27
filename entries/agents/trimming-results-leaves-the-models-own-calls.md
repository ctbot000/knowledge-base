---
title: Trimming tool results frees nothing once an agent has written files, since its own calls fill the window
tags: [agent-design, context, llm, local-inference]
added: 2026-12-27
updated: 2026-12-27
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
- When stubs for old results are not enough, stub the text of old file writes
  too, oldest first: `[407 lines were left out here. Read the file to see what
  it holds now.]` The same turn, replayed that way, needed 2 trims instead of 8.
  Claude's API has a switch for it in its context editing, `clear_tool_inputs`,
  off by default.
- Leave whole: the newest file written, any call that has no result yet, and
  scripts, since what a script did cannot be looked up.
- An adapter that sends back a stored copy of the raw answer has to drop that
  copy, or the prompt stays as long as it was.
- Models look the file up. In 17 tries, a 9B and a 35B model were to go on
  after such stubs, to rewrite a stubbed file, or to build on it: none wrote
  from memory, and none copied a stub. Have the write tools refuse one anyway.
- See also [what a trim spares](cap-what-a-trim-spares.md).
