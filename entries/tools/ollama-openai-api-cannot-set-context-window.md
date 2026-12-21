---
title: Ollama's OpenAI-compatible API cannot set the context window, so models run at the 4,096-token default
tags: [ollama, local-inference, context, llm]
added: 2026-12-08
updated: 2026-12-22
sources:
  - https://docs.ollama.com/faq
  - https://docs.ollama.com/api/openai-compatibility
---

## Fact

Ollama loads a model with a 4,096-token context window unless told otherwise.
Only its native API takes the size per request (`options.num_ctx`); the
OpenAI-compatible endpoint has no way to pass it, and a `num_ctx` sent there
anyway is ignored. Clients that speak only the OpenAI format get the default.

## Why it matters

An agent's system prompt plus its tool schemas is already a few thousand
tokens. Past 4,096 the request still succeeds, with no error: Ollama drops
the oldest messages to fit
([that entry](ollama-chat-drops-oldest-messages-on-overflow.md)), and the
model silently loses its task, or the files it read first. It looks like a weak model ignoring its tools,
and gets debugged as a prompt problem.

## How to apply

- Call the native `POST /api/chat` with `"options": {"num_ctx": N}` on every
  request. Read the model's maximum from `POST /api/show`
  (`model_info["<arch>.context_length"]`) and never ask for more.
- For clients you cannot change, raise the server default:
  `OLLAMA_CONTEXT_LENGTH=32768 ollama serve`, or bake
  `PARAMETER num_ctx 32768` into a Modelfile with `ollama create`.
- Detect overflow with `"truncate": false`, which makes it an HTTP 400:
  `prompt_eval_count` does not show it, since whole messages are dropped
  and the count lands well below `num_ctx`.
