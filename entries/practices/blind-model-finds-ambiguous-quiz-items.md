---
title: A small model answering blind finds the quiz items that have a second right answer
tags: [testing, llm, content, education]
added: 2026-12-24
---

## Fact

Where each item accepts one answer (a gap in a sentence, a picture quiz, a
crossword clue), give a small model exactly what the user will see, without the
answer, and compare. Its misses, and the items where another answer gets a
large share of its probability, are mostly the ones where another answer fits.

## Why it matters

Whoever writes or reviews an item knows its answer, so it reads as obvious. A
user who types "store" for "shop", "stone" for "rock" or "shoes" for "shoe" is
told they are wrong. In a list of 200 words, each with an emoji and a sentence
with a gap, a careful read had named 19 words to fix. A 4B local model missed
32, about 20 of them real and new. With those items reworded or swapped it got
194, and the last six were its own slips.

## How to apply

- Send one request per item, at temperature 0, asking for the answer only.
  Give it no list to choose from: that hides the second answer.
- Look at the runners-up too, not only at what it said (in Ollama's
  `/api/chat`, `"logprobs": true, "top_logprobs": 5`). Reading every item where
  a wrong first token has 15% or more finds "jacket" behind a right "coat".
- Read what it flags; do not aim for 100%. A small model also misses for its
  own reasons: it ignores grammar ("one grapes") or misreads an emoji.
- Fix an item by naming the rival in it ("A coat is longer than a jacket") or
  by letting the grammar rule it out ("one", "an"), before swapping the item.
- It does not find a wrong picture beside a sentence that settles the answer by
  itself. That still takes a look at each picture.
