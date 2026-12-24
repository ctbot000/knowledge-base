---
title: On models with linear-attention or sliding-window layers, Ollama resumes a cached prompt only at a saved checkpoint, not at the first changed token
tags: [ollama, local-inference, context, kv-cache]
added: 2026-12-19
updated: 2026-12-25
sources:
  - https://github.com/ggml-org/llama.cpp/blob/b13085/tools/server/server-context.cpp
  - https://github.com/ggml-org/llama.cpp/blob/b13085/common/common.h
  - https://github.com/ollama/ollama/blob/v0.40.22/api/types.go
  - https://github.com/ollama/ollama/blob/v0.40.22/mlxrunner/prefix_cache.go
---

## Fact

A full-attention layer keeps a key and a value for every token, so a cache
can be cut back to any point. A linear-attention (recurrent) layer keeps
one running state, and a sliding-window layer drops what falls out of its
window; neither can be rewound. So the server saves the whole state at a
few **checkpoints** and, when a prompt changes, resumes at the last one
before the change, or reads it all again. Ollama runs GGUF models with
llama.cpp's server (`ollama ps` shows the runner), which keeps up to 32
checkpoints per slot (`n_ctx_checkpoints`); at Ollama's default batch of
512 it takes two near the end of every prompt, 512 and 4 tokens before
it. Ollama's own MLX runner does the same in `prefix_cache.go`.

## Why it matters

Measured with Ollama 0.40.22 (llama.cpp b13085) on Apple silicon:
changing one line of a raw 10,000-token prompt, early or late, left 0
tokens reused on a 9B hybrid model (8 of 32 layers full attention) and on
gemma3:4b (sliding windows of 1,024 tokens). In two 40-request agent
chats, each unchanged request reused all of the one before but its last 4
tokens, and every trim of old results fell back to a checkpoint far
behind it: near the end of the first prompt, and later exactly 512 tokens
before the end of an earlier request.

Two builds of one model can differ. With Ollama 0.40.25 on a 16 GB Mac,
16 requests shared a 4,100-token system prompt and differed after it: the
GGUF build of Gemma 4 12B reused all but the last 60 tokens or so (5 s an
answer), the MLX build none (15 to 19 s), logging `cache miss total=4184
matched=4134 cached=0`.

## How to apply

- Keep what was sent unchanged and append to it.
- When something must change (trimming old results), change it rarely and
  in one go: where the change starts barely matters.
- Read `prompt_eval_cached_count` after a change: a count 4 or 512 tokens
  short of an earlier prompt's length is a checkpoint, not a broken cache.
- Check the model's layers before assuming prefix reuse (`ollama show -v`).
- Before picking an `-mlx` tag over a GGUF one, send two such requests to
  each and compare the second one's time and `prompt_eval_cached_count`.
