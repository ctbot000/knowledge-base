---
title: A model server that fails in the middle of an answer can write its error into the text and close the answer as complete, and an agent takes that for success
tags: [agent-design, local-inference, llm, errors, omlx]
added: 2026-12-28
sources:
  - https://github.com/jundot/omlx/releases
---

## Fact

Once an answer has begun to stream, the server has already sent HTTP 200 and
can no longer refuse the request. Some servers then put the error into the
answer, as text, and end it with the usual stop reason. oMLX 0.8.9, out of
memory in mid-answer, ends with `[Error: Request aborted during generation:
process memory limit exceeded …]` and `end_turn`.

## Why it matters

To an agent loop this is an answer without a tool call, so the turn is over.
Claude Code reported `success`, with the error as the end of its result, after
5 requests and no work done. Nothing in the status, the stop reason or the
exit tells it from a finished run.

## How to apply

- In a loop of your own, look at the end of the last text before you accept
  it. If it matches how the server words its errors, treat the request as
  failed, and send it again.
- Around a harness that you cannot change, check its final result the same
  way. A last answer that stops in the middle of a sentence is the other sign.
- When you write a server, send an error event once the stream has begun
  (`event: error` in the Anthropic format), and never a normal stop reason.
- Check again after an update of the server: oMLX 0.8.10.dev1 already sends
  such an event after the text.
