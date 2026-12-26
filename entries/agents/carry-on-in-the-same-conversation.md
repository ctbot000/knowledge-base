---
title: An agent out of steps should get more in the same conversation, not a fresh try from a hand-off note
tags: [agents, llm, context, agent-design]
added: 2026-12-04
updated: 2026-12-27
---

## Fact

When an agent loop runs out of its step budget and is restarted fresh, seeing
only the task and a short note the last try wrote, the new try finds its way
around the code all over again. In one measured task, each of three 100-step
tries spent its first 50 to 60 steps looking around before its first edit,
although the note said what was done and what was left.

## Why it matters

A note holds conclusions, not the reading behind them: where things are, how
the code does similar things, which guesses turned out wrong. The new try
rebuilds that from scratch, so a budget split into tries goes mostly on
re-reading, and a big change never gets the steps it needs.

## How to apply

- Extend the budget inside the same conversation, as a long session with
  context compaction does, rather than starting a new one.
- Keep the conversation bounded by trimming the oldest tool results to a
  stub instead of dropping turns. Trim in one go past a limit, so the cached
  prompt prefix stays stable between steps.
- At each extension, have the model write where it stands (done, left, check
  first) and put that in the conversation as a message. It works like the
  summary after compaction, near the end where the model attends best. Ask it
  to say that before any tool call; asked for "notes", a small model calls a
  tool instead ([why](asked-for-notes-a-model-writes-a-file.md)).
- Restart any step-count nudges ("change something by now") from the
  extension, not from step 0.
- Keep the hand-off note for a genuinely later try, after a human has looked
  and the code may have moved on.
