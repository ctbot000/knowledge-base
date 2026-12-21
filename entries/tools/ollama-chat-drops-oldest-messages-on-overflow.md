---
title: Ollama's chat API fits an over-long conversation by silently dropping its oldest messages, unless truncate is false
tags: [ollama, local-inference, context, llm]
added: 2026-12-22
sources:
  - https://github.com/ollama/ollama/blob/v0.40.22/server/prompt.go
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

- Send `"truncate": false` and handle the 400: trim what matters least
  (the harness knows; the server only knows what is oldest), then retry.
- Better, estimate each prompt before sending it and keep it, plus room
  for the answer, under `num_ctx`.
