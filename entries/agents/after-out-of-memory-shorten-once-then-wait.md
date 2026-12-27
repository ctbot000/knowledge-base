---
title: When a model server runs out of memory, shorten the prompt once and then wait; the next failure says nothing about length
tags: [agent-design, local-inference, memory, omlx]
added: 2026-12-27
sources:
  - https://github.com/jundot/omlx/blob/v0.8.9/omlx/process_memory_enforcer.py
---

## Fact

A server on a computer that is also used for other things has a memory limit
that moves with those other programs. On a 32 GB Mac, one model served by oMLX
gave up at 43,000 tokens, and within a quarter of an hour at 32,000 and at
28,000. Right after such a failure its memory is still full: a prompt half as
long, sent a moment later, failed too.

## Why it matters

A loop that takes each failure for "the prompt is too long" shrinks its window
each time, down to where the agent can no longer work, and keeps it that small
after the memory is back.

## How to apply

- First failure with a long prompt: shorten it, and go on with a window as
  large as the prompt that failed. Wait a few seconds before sending it: macOS
  reports freed memory up to a second late.
- Failure again, or with a prompt far shorter than one that went through: do
  not shrink. Send it again after 15 and 30 seconds, then stop with the
  server's own words, which often name the cause.
- Do not count on the window the server lists. It is the model's, not what
  the memory holds, unless somebody measured it (oMLX has a *Context
  Benchmark* for that, which then sets the listed one).
- An agent that cannot shorten its prompt, such as Claude Code, ends its turn
  there. Give it a window that makes it summarize well before.
