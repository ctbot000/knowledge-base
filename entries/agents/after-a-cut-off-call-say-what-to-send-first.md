---
title: After a tool call that was cut off, tell the model what to send first and how many lines; "in smaller parts" is mostly cut off again
tags: [agent-design, tool-calling, llm, local-inference]
added: 2026-12-23
sources:
  - https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons
  - https://docs.z.ai/api-reference/llm/chat-completion
---

## Fact

An answer that reaches its output limit, or the window's end, in the middle
of a tool call must not run: half a file can parse as a whole one. What the
harness says next decides how soon the work goes on.

A 9B model told to "try again in smaller steps (for example, write a long
file in parts)" was cut off again in its next answer in 7 of 8 tries. Told to
leave the long parts out first and add them about 10 lines at a time, in
2 of 8. Given enough requests it wrote the file either way, but started it
sooner with the better words.

## Why it matters

"In parts" leaves open which part and how long, and a small model answers
that with all of it. Each repeat costs a whole answer at full length: the
slowest request there is on a local model, for nothing.

## How to apply

- For a new file: "Write the file without its long parts first (empty
  lists, empty functions). It may be incomplete for now: add those parts
  with Edit, about N lines in each answer." Saying that it may be
  incomplete matters; the task asked for all of it.
- For an edit: "Send an Edit with just the first N lines of the change now",
  and the next N in the next answer. "Only the first part" or "the first few
  lines" brought the whole change again 4 times in 9, a number never (3
  tries).
- Take N from the room an answer has left, about a quarter of it: the model
  may think first, and a part that is too large costs more than one that is
  too small.
- Count cut-off answers in a row, and stop after three with a message that
  names the output limit and the window.
- Know every stop reason that means it. Claude and Z.ai's GLM report the
  window's end as `model_context_window_exceeded`, not `max_tokens` or
  `length`; Ollama can report either limit
  [as an error](../tools/ollama-cut-off-tool-call-is-an-error.md).
