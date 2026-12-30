---
title: A model that mistypes a word in a line keeps mistyping it there, though it writes the word right elsewhere
tags: [llm, agent-design, i18n, local-inference]
added: 2026-12-27
updated: 2026-12-30
sources:
  - https://arxiv.org/abs/2206.02369
---

## Fact

Each repetition of a text in the prompt makes the next one likelier, slips
included. A Qwen4-35B-A3B agent wrote one Korean word with its second half in
Japanese letters, saw it, and set out to mend it. In 6 of the next 14 requests
it typed the line anew, wrong each time, until the slip stood in its prompt 17
times. It spelled the word right in searches. Asked in a new conversation it
was right 12 times of 12, four of them by correcting that same line.

Three days later the same model did it with a Chinese word in a Korean comment:
two failed edits, then a script with 24 versions of the line, 21 of them with
the Chinese word. The one that came out clean leaves that half of the sentence
out.

## Why it matters

It looks like a model that does not know the word, or an edit tool that fails.
More tries make it worse, since each puts the slip in the prompt once more. In
that turn a third of the steps went into one word of a test's title.

## How to apply

- When an agent mends the same line for the third time, stop it. Hand that line
  to a new conversation, or correct it yourself.
- Say it without that word. That is what worked within the same conversation.
- In a loop: count edits of the same line that leave it wrong, and say so.
- Code points do not help by themselves. The model read its slip as another
  one, and replaced letters that were not there.
- A scan for letters of other scripts finds such slips. The same model had left
  Chinese and Russian words in its Korean comments, too.
