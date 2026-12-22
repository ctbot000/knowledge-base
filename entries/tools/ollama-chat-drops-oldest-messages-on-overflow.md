---
title: Ollama's chat API silently drops the start of a conversation that outgrows the window, unless truncate and shift are false
tags: [ollama, local-inference, context, llm]
added: 2026-12-22
sources:
  - https://github.com/ollama/ollama/blob/v0.40.22/server/prompt.go
  - https://github.com/ollama/ollama/blob/v0.40.22/server/sched.go
  - https://github.com/ollama/ollama/blob/v0.40.22/api/types.go
---

## Fact

When a chat's rendered prompt is longer than `num_ctx`, `POST /api/chat`
drops whole messages from the front until the rest fits, keeping every
system message and always the newest one (`chatPrompt` in
`server/prompt.go`). It answers HTTP 200 and logs the cut only at debug
level. With `"truncate": false` in the request, the same chat fails at
once: HTTP 400, `request (3260 tokens) exceeds the available context size
(2048 tokens), try increasing it`.

An answer that runs into the end of the window can do it again. By its
source (`canContextShift` in `server/sched.go`), Ollama then shifts a model
that has no vision projector: it discards the oldest tokens and writes on.
With `"shift": false` the answer ends there, `done_reason: "length"`. Both
fields date from Ollama 0.12.6.

## Why it matters

In an agent chat the first message after the system prompt is the task,
so the task goes first. Measured with Ollama 0.40.22 and a 9B model: a
secret word in a 3,200-token message, a 2,048-token window, then a
question; Ollama read 48 tokens and the model answered UNKNOWN. In a
40-request agent run, one answer that read eight files sent the next
prompt to about 143% of the window, and the model's next answer set out
to explore the project "before deciding how to help". The prompt that is
read then sits well below `num_ctx`, so a check for a prompt that fills
the window never fires.

## How to apply

- Send `"truncate": false, "shift": false` and handle the 400: trim what
  matters least (the harness knows; the server only knows what is oldest),
  then retry. The server refuses before reading, so a retry is cheap.
- Match both wordings. With shift off, a model that could have shifted is
  refused in Ollama's own words, without sizes: `the prompt is longer than
  the context length currently available to the model; …`.
- Better, [estimate each prompt](../agents/estimate-prompts-from-the-last-count.md)
  before sending it, and keep it, plus room for the answer, under `num_ctx`.
