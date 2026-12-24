---
title: Ollama keeps one loaded copy of a model's weights and reloads it whenever a request wants another context window
tags: [ollama, local-inference, context, prompt-cache, performance]
added: 2026-12-24
sources:
  - https://github.com/ollama/ollama/blob/v0.40.22/server/sched.go
---

## Fact

The window (`num_ctx`) is fixed when a model is loaded. A request that names
another size, or that gets the server's default because its API cannot name
one, makes Ollama unload the model and load it again, and the prompt cache
goes with it. Names do not matter: two names for the same weights, such as a
copy made with `ollama create`, use one loaded model as long as their windows
are equal.

## Why it matters

Two clients that take turns on one model with different sizes reload it at
every turn (3 to 5 seconds for a 9B model) and re-read their whole
conversations, which takes far longer. Nothing reports it; the model only
seems slow. With equal windows, each client's next prompt still came from the
cache after the other had read 10,000 tokens in between.

## How to apply

- Give every client of a model the same window, the largest that any of them
  needs. In a program, settle it when a request is about to go out, not when
  a client joins: one that started earlier keeps asking for its old size.
- To see it, watch `context_length` in `GET /api/ps` while they take turns.
- The disk space of a model is freed only when all its names are removed.
