---
title: llama.cpp's server tells a client the window of one request and the reasoning levels its model knows; its model id is a file path
tags: [llama-cpp, local-inference, context, reasoning, privacy]
added: 2026-12-29
sources:
  - https://github.com/ggml-org/llama.cpp/blob/b13368/tools/server/README.md
  - https://github.com/ggml-org/llama.cpp/blob/b13368/tools/server/server-context.cpp
  - https://github.com/ggml-org/llama.cpp/blob/b13368/tools/server/server-chat.cpp
  - https://github.com/ggml-org/llama.cpp/blob/b13368/src/llama-kv-cache.cpp
---

## Fact

`llama-server` (checked at build b13368) answers what a client would otherwise
have to be configured with:

- `GET /v1/models`: `data[].meta.n_ctx` is what one request may take, prompt and
  answer together. It is the `-c` value as split by `--parallel`, and the memory for
  it is allocated when the server starts. `n_ctx_train` beside it is only what the
  model was trained for, on one server 32 times as much.
- `GET /props`: `chat_template_caps.reasoning_effort_levels` lists the levels that
  the chat template tells apart, lowest first, and `reasoning_effort_rejected`
  those that end in a 400. A request names one in `reasoning_effort`, or in
  Anthropic's format in `output_config.effort`. Claude Code sends `high` there to a
  model that it does not know, unless the Agent SDK's `effort` says otherwise.
- The model's `id` is the path of its file on that computer, unless the server was
  started with `--alias`. Every streamed chunk repeats it.

## Why it matters

A client that takes `n_ctx_train` for the window sends prompts that are refused
with `request (N tokens) exceeds the available context size (M tokens)`. One that
offers every level gets a 400 for some. And one that logs or publishes what the
server sent publishes the folders, and often the user name, of another computer.

## How to apply

- Read `meta.n_ctx`; in router mode, where the server was started without a model,
  each entry has `context_length` instead. Use all of it: a smaller window in the
  client saves no memory, and only cuts the conversation earlier. But set no time
  limit on the answer: 113,000 tokens sent at once were read for 17.5 minutes.
- Show the file's name without folder and `.gguf`. With one model, the server
  ignores the `model` of a request, so the short name can be sent, too. In router
  mode the names must go back as they came.
- Strip the path from recordings before sharing them.
