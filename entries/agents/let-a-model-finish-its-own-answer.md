---
title: To test why a long answer went wrong, send the model its own answer up to that point and let it finish
tags: [llm, testing, agent-design, local-inference]
added: 2026-12-27
---

## Fact

When the fault is in the middle of a long answer, such as one function of a
500-line file, the answer need not be written again from the start. Send the
recorded prompt with the model's own answer up to the line before the fault,
and it writes on from there. Change one thing in the prompt, and compare.

## Why it matters

A try costs only the tokens after the cut: 30 seconds in place of seven minutes
on a laptop, so eight tries a way are affordable where one was not. And all of
them share the same beginning, so a difference comes from the change.

It also corrects the first explanation. A function had come out half finished,
and half of its pattern was missing in the prompt. With that same prompt the
model finished it eight times of eight. What was missing explained the wrong
lines in it, not the early end.

## How to apply

- Chat endpoints mostly begin a new answer. Render the chat to text with the
  model's template and use a raw completion. In Ollama, `/api/chat` with
  `"_debug_render_only": true` returns the text, and `/api/generate` with
  `"raw": true` takes it. That debug field is not documented, so check that
  the prompt's token count matches the recorded one.
- Include all that came before the cut in the raw answer: the thinking and its
  closing tag, the text, and the opening of the tool call.
- Stop at the end of the part in question with a stop sequence.
- Judge by running the code against stubs, not by looking for the right words
  in it: functions that had all of them still failed.
- The prompt is read once and then cached, so do all tries of one way in a row.
