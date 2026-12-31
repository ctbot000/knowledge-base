---
title: An agent loop's trim that spares the newest exchanges whole can stop far above its target, so the next trim comes at once
tags: [agent-design, context, llm, local-inference]
added: 2026-12-25
updated: 2026-12-31
---

## Fact

What a trim leaves decides how soon the next one comes. A loop that turns
old tool results into stubs from 70% of the window down to 30%, but always
spares the newest two exchanges, stops where those two do: when one answer
reads three files, they alone can be more than the 30%. Measured in a 64K
window: 42% left on average, two or three reads of room, 15 trims in 40
requests.

A larger window does not help while a tool result may take a fixed share of
it: at 10% a read, twice the window is full after as many reads.

## Why it matters

The target in the code looks right, so the loop seems tuned. In the turn it
trims every second or third request: 75 of 80 results were gone by the end, a
9B model read 20 files 71 times, and a local server read nearly the whole
prompt anew each time
([what that costs](small-window-trimming-reprocesses-prompt.md)).

## How to apply

- Log the prompt after each trim, not only that one happened, and compare it
  with the target.
- Give what is spared a budget in tokens (half the target, say) rather than a
  number of exchanges.
- Look for the same in a library: `SummarizingCompaction` of Pydantic AI Harness
  1.1 spares 20 messages unless `keep_tokens` is set. In a 10,000-token window
  it wrote a summary before every step, and long files overflowed the window.
- Size a tool result to the room between two trims, not to the window. The
  same turn replayed: results half as long made 7 trims of 15, sparing one
  exchange instead of two made 11, both together 7. Sparing one, and trimming
  one request later so that the model can first say what it learned, made 8,
  with 17,400 tokens left instead of 28,400.
- Such a replay (recorded results, other rules) is cheap and shows the number
  of trims. It cannot show what the model would have done differently.
