---
title: Ollama's OpenAI- and Anthropic-compatible APIs cannot set the context window, so models run at the server's default, 4,096 tokens on a small GPU
tags: [ollama, local-inference, context, llm]
added: 2026-12-08
updated: 2026-12-25
sources:
  - https://docs.ollama.com/faq
  - https://docs.ollama.com/context-length
  - https://docs.ollama.com/api/openai-compatibility
---

## Fact

Unless told otherwise, Ollama picks a model's context window by the GPU's
memory: 4,096 tokens under 24 GiB, 32K up to 48 GiB, 256K above. Only its
native API takes the size per request (`options.num_ctx`). The
OpenAI-compatible endpoints and the Anthropic one (`/v1/messages`) have no way
to pass it, and a `num_ctx` sent there anyway is ignored. Clients that speak
only those formats get the default.

## Why it matters

An agent's system prompt plus its tool schemas is already a few thousand
tokens. Past 4,096 the request still succeeds, with no error: Ollama drops
the oldest messages to fit
([that entry](ollama-chat-drops-oldest-messages-on-overflow.md)), and the
model silently loses its task, or the files it read first. It looks like a
weak model ignoring its tools, and gets debugged as a prompt problem.

Only when the system prompt and the newest message do not fit by themselves is
there an error: `request (13093 tokens) exceeds the available context size
(4096 tokens)`. That is how Claude Code on a local model ends at its first
request.

A prompt that just fits is worse to spot: it leaves no room for the answer,
which ends after a few tokens with HTTP 200 and `done_reason: "length"`.
With structured output that is a JSON parse error, and looks like a model
too weak to write JSON. So check `done_reason` before parsing.

## How to apply

- Call the native `POST /api/chat` with `"options": {"num_ctx": N}` on every
  request. Read the model's maximum from `POST /api/show`
  (`model_info["<arch>.context_length"]`) and never ask for more.
- For clients you cannot change (Claude Code with `ANTHROPIC_BASE_URL`, say),
  raise the server default:
  `OLLAMA_CONTEXT_LENGTH=32768 ollama serve`, or give them a copy of the model
  with the window written in:
  `POST /api/create {"model": "copy", "from": "model", "parameters": {"num_ctx": 65536}}`.
  That takes a fraction of a second, keeps the original's other settings and
  shares its weights
  ([in memory too](ollama-reloads-a-model-when-num-ctx-changes.md)).
- Detect overflow with `"truncate": false`, which makes it an HTTP 400:
  `prompt_eval_count` does not show it, since whole messages are dropped
  and the count lands well below `num_ctx`.
