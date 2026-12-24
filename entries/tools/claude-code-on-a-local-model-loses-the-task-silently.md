---
title: Claude Code on a local model can lose your task, or its own second system message, without any error
tags: [claude-code, ollama, local-inference, context, chat-template]
added: 2026-12-24
updated: 2026-12-25
sources:
  - https://github.com/ollama/ollama/blob/v0.40.25/server/prompt.go
  - https://github.com/ollama/ollama/pull/18697
---

## Fact

Claude Code (2.1.337) sends its first request as `system`, one user message
(your `CLAUDE.md` files, then the task) and a second `system` message after it
(working folder, date, skills). Two things can go wrong on a local model:

- **The window is too small.** Of a prompt that is too long, Ollama (0.40.22
  to 0.40.25) keeps the system messages and the last message, and here the
  last one is a system message. So the user's is dropped, with the task. If
  the rest fits, the answer is HTTP 200; if not, the error counts only the
  rest.
- **The chat template skips it.** Some templates write out only the system
  messages at the start of a conversation (ornith-1.5's does). The model
  never reads the second one, and nothing says so.

## Why it matters

The model goes to work without a task: in a 16,384-token window, a 9B model
read 13,144 of some 24,000 tokens, thought "The user hasn't given me a
specific task yet" and began to list files. It looks like a weak model. Over
`/v1/messages`, an 11,700-token user message with a one-line system message
after it came back with `input_tokens: 35` and a friendly hello.

## How to apply

- Size the window for the whole prompt, 20,000 tokens and more, not for what
  the error says
  ([how to set it](ollama-openai-api-cannot-set-context-window.md)).
- Compare `input_tokens` with what the harness thinks it sent. Far less means
  that a message is gone. In a stream, take it from `message_delta` and add
  `cache_read_input_tokens`: Ollama's `message_start` only has an estimate of
  the whole prompt, so keeping the larger of the two counts it almost twice.
- Test a template with a secret word in a system message after the user's. Ask
  Ollama for the text it writes with `"_debug_render_only": true` in the
  request to `/api/chat`.
