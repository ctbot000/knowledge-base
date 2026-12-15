---
title: A Mac's GPU gets only part of its unified memory, so a local model must fit Metal's working set, not the RAM
tags: [local-inference, apple-silicon, ollama, memory]
added: 2026-12-16
sources:
  - https://developer.apple.com/documentation/metal/mtldevice/recommendedmaxworkingsetsize
  - https://docs.ollama.com/faq
---

## Fact

On Apple Silicon, Metal's `recommendedMaxWorkingSetSize` is the memory the GPU
should use, and it is well below the RAM: 11.84 GiB on a 16 GB M5, about
10.7 GiB on earlier 16 GB Macs. llama.cpp-based runners such as Ollama size GPU
offload against it; layers that do not fit run on the CPU.

## Why it matters

A model whose download fits in RAM can still miss the GPU. A 14 GB model on a
16 GB Mac runs partly on the CPU, several times slower, and pushes the apps
sharing that RAM into swap. The KV cache for the context window comes out of
the same budget, so a model that fits at 4K context can spill at 32K.

## How to apply

- Read the number instead of guessing (save as `gpumem.swift`, run
  `swift gpumem.swift`); llama.cpp also logs it when it loads a model:

  ```swift
  import Metal
  print(MTLCreateSystemDefaultDevice()!.recommendedMaxWorkingSetSize)
  ```

- Keep weights plus the KV cache at the context you will actually use under
  it, with room left for the OS and the apps running beside the model.
- After a load, `ollama ps` should say `100% GPU`; a CPU/GPU split means the
  model or its context did not fit.
