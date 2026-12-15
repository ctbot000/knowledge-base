---
title: A model card's benchmark scores compare only within that card
tags: [llm, benchmarks, model-selection, local-inference]
added: 2026-12-16
sources:
  - https://huggingface.co/ornith-ai/Ornith-1.5-9B
  - https://ollama.com/library/mimo-v2.6
---

## Fact

Each model card's numbers come from its maker's own harness: scaffold, prompts,
chat template, number of attempts. The same base model scores differently from
one card to the next. In two 2026 fine-tune cards, Qwen3.5-9B is listed at 53.2
and at 60.0 on SWE-bench Verified, and at 21.3 and 27.0 on Terminal-Bench 2.1.

## Why it matters

Ranking models taken from different cards ranks harnesses as much as models. A
gap of several points between two cards can be pure scaffold, and a fine-tune
picked that way can do worse in your own agent loop, where its tool-call format
and chat template matter more than the headline score.

## How to apply

- Compare a fine-tune only with the base model in its own table: read its gain
  over the base, not its absolute number.
- Treat any comparison across cards as a hypothesis. Settle it by running the
  candidates through your own harness on your own tasks, several runs each.
- Weigh numbers that name their harness and run count ("Terminus-2", "avg@3")
  above bare ones, and discount runs made with a modified chat template.
