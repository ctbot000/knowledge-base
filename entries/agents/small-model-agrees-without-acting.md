---
title: A small model agrees in words and leaves the action out; check the few commands that matter against the user's own words
tags: [llm, structured-output, local-inference, agent-design]
added: 2026-12-25
updated: 2026-12-25
---

## Fact

Asked for something plain, a small model may say yes and not do it. The reply
reads "OK, I'll stop!" and the action field says "none", or names a related
action: stop for take down, "build a fountain" for the ready-made fountain it
was told to place by its key. Or it turns down what its prompt lists as possible.
Clearer general rules in the prompt barely help; a line about this very
request, right after the user's words, does.

## Why it matters

To the user this is worse than a refusal: they were told yes. Measured with
Gemma 4 E4B as a game character, answering in JSON: of 14 ways to say "stop"
or "take it down" in two languages, 3 were agreed to and not done, and 2 with
a clearer prompt. Of 28 plain requests for a thing it could make, 7 went to
the wrong field, which the program would have met with an apology.

Of 22 more such requests, it did 15 by itself and turned 3 down ("I can't
build a sea bridge today"). With "You have just that (its key): say yes, and
put it down" under the user's line, it did all 22.

## How to apply

- Pick the few commands a user must be able to rely on, and recognise their
  plain forms in code. When the user's line is one, correct the action and
  keep the words.
- Tell the model what the code recognised, as the last thing before it
  answers. Correcting the action alone leaves words that say no.
- Match strictly: the line has to be that request and nothing else ("make a
  rocket", not "make the rocket red" or "I made a rocket"). Leave everything
  else to the model.
- Let a question back stand ("a small one or a big one?"): there, no action
  is right.
- When a value belongs in one field and turns up in another, move it.
