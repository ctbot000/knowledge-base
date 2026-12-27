---
title: oMLX leaves out a tool call that max_tokens cut off, and only the token count gives it away
tags: [omlx, tool-calling, agent-design, local-inference]
added: 2026-12-27
sources:
  - https://github.com/jundot/omlx/blob/v0.8.9/omlx/server.py
  - https://github.com/jundot/omlx/pull/4613
---

## Fact

When `max_tokens` ends an answer in the middle of a tool call, oMLX (0.8.9)
sends neither the call nor its text: over `/v1/chat/completions` the answer
ends with `finish_reason: "length"`, no `tool_calls`, and at most the prose
that came before. `usage.completion_tokens` still counts the lost tokens. It
is on purpose: the length finish is taken as report enough.

## Why it matters

An agent loop sees a short or empty answer that reached its limit, takes it
for long thinking, and asks the model to think less or simply to go on. The
model then writes the same long call again, to lose it again: at 37 tokens a
second, 16,000 of them are seven minutes.

## How to apply

- On `finish_reason: "length"` without a call, compare
  `completion_tokens - reasoning_tokens` with the characters that arrived.
  More tokens than characters means that a call was lost, since hardly any
  text takes a token for each character.
- Then ask for a shorter call, and
  [say what to send first](../agents/after-a-cut-off-call-say-what-to-send-first.md).
- Servers differ here: Ollama turns the same case
  [into an error](ollama-cut-off-tool-call-is-an-error.md).
