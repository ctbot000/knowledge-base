---
title: Ollama always loads a model's image and audio part; a copy made from the weights file alone leaves it out
tags: [ollama, local-inference, memory, gguf]
added: 2026-12-25
sources:
  - https://github.com/ollama/ollama/blob/v0.40.25/llm/llama_server.go
  - https://docs.ollama.com/api/create
---

## Fact

A multimodal model has a second file, the projector, which Ollama loads with
the weights even when every request is text. No request option turns it off.
A copy created from the weights blob alone does without it, shares that blob
(no extra disk space) and is made in under a second.

## Why it matters

The projector of Gemma 4 E4B is 1 GB, held for nothing in a text-only
program. With the rest mapped instead of copied, the memory out of reach of
other programs went from 7.4 GB to 3.6 GB.

## How to apply

- `POST /api/show` gives a `modelfile` with one `FROM …sha256-<digest>` line
  a file, the weights first, and the `template`, `renderer`, `parser` and
  `parameters`. Then:

  ```json
  POST /api/create
  { "model": "my/model-text", "files": { "model.gguf": "sha256:<digest>" },
    "template": "…", "renderer": "…", "parser": "…", "stream": false }
  ```

- Carry the renderer and parser over. Without them the copy answers, but
  its prompts are laid out wrongly.
- Send `"use_mmap": true` in `options` too. Weights read from the file can be
  dropped by the system when unused, such as a large table of embeddings.
- Pulling a newer version of the model does not change the copy.
