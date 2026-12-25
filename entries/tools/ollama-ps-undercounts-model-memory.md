---
title: On a Mac, `ollama ps` can show a tenth of the memory a model holds; measure what the system cannot reclaim
tags: [ollama, local-inference, apple-silicon, memory]
added: 2026-12-25
sources:
  - https://github.com/ollama/ollama/pull/19324
---

## Fact

SIZE in `ollama ps` (and `size` in `/api/ps`) is added up from the buffer
lines the runner logs, and a line that repeats replaces the one before.
Weights mapped from the file arrive as many such lines, so only the last one
counts. A 12B model with mapped weights showed 0.7 GB and held more than
8 GB; a 4B one, copied into memory, showed 3.3 GB with a process of 7.4 GB.
Seen with 0.40.25; a fix has been proposed, not merged.

## Why it matters

Choosing a model for a small computer by that column picks one two or ten
times too big, and the other programs pay for it in swap.

## How to apply

- Measure the whole system, since GPU memory is wired outside the process.
  From `vm_stat`, wired + anonymous + compressed pages, before a load and
  while it answers: the difference is what no other program can have.
- `footprint <pid>` of the runner shows its own memory but not the mapped
  file, which `vmmap -summary <pid>` lists. Mapped weights are not free
  either: the GPU wires those it uses.
- Measure again after `ollama stop`, to see that all of it comes back.
