---
title: One long tool result can take an agent's prompt over a price step, and then every token of the request costs more
tags: [agent-design, cost, context, tools, claude]
added: 2026-12-30
updated: 2026-12-31
sources:
  - https://platform.claude.com/docs/en/about-claude/pricing
---

## Fact

Some models cost more once a prompt is over a certain length, and the higher
price is for the whole request: what was there before, what comes from the
cache, and the answer. Claude Haiku 5.5 costs five times as much over 100,000
tokens. An agent at 96,593 tokens opened a web page to read one line of it, got
the text of the whole page, 35,451 tokens, and paid $0.042 for the next request.
The 25 requests before it had cost $0.051 together.

## Why it matters

A cap on tool results that only protects the window does not catch this. The
result was within the cap, and the window was a third full. A local model pays
in time instead: the same page was 28,230 tokens for a 30B model, which read for
4 min 40 s, although its script had returned the answer in one line.

## How to apply

- Cap a result by what it is worth, tool by tool. Look at what your recorded
  results hold: of 23 page texts, 21 had fewer than 3,700 characters, so a cap
  of 4,000 would have cut only the two that did the harm.
- When a script returns a value, that is the answer. Send little of the page
  along with it.
- Say in the result that it was cut, and how to get at the rest. Then the model
  finds it: asked which 2 of 3,000 tests on a page fail, Haiku did 3 times out
  of 3 with a cap of 4,000 characters, for a third of what it cost with 40,000.
  The two were in the part that was cut either way.
- In a cost report, price each request on its own, and show the dearest one. A
  turn's sum hides that a single request was almost half of it.
