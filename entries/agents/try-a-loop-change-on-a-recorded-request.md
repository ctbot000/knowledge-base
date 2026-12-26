---
title: Try a change to an agent loop on one recorded request first, and look only at the model's next step
tags: [agent-design, llm, testing, context]
added: 2026-12-25
updated: 2026-12-27
---

## Fact

A change to what a loop puts in the prompt (notes, a reminder, another way of
trimming) can be tried without a run. Take the recorded request from the
moment it went wrong, put the change in, send it several times, and see what
the model does next. A step takes a minute on a laptop where the run took an
hour, and every try starts from the same place.

## Why it matters

Ideas that sound right fail this test. A 9B model kept going back to files
that its loop had trimmed away, and never began to write, so notes written
before a trim looked like the cure. The request after a trim was sent again 32
times: as it was, with the trim undone, with the model's own earlier plan,
with its notes, and each of these with a reminder to start. It read on every
time. Undoing the trim was not enough, and notes only made it read less.

## How to apply

- Record requests whole, or enough to rebuild them: a trace that shortens
  long results cannot be sent again.
- Send it as it was, too, and with the suspected cause taken away. If the
  model does the same without it, that cause alone does not explain it.
- Say what the control leaves in place. Undoing the last trim left 44 results
  of earlier ones as stubs, and the model asked for some of those files next.
- Look at what the model does on the way, too. Asked only for notes, before
  the trim, it went straight on to write a file in two tries of four. That lead
  held: asked for both in one answer, it began in half of the tries.
- Try it at more than one moment. One wording got a start in 3 tries of 4 at
  this request, and in 0 of 4 at the turn's first trim.
- Read what a call was for, not only its name: there, the file it began to
  write was [its notes](asked-for-notes-a-model-writes-a-file.md).
- Four tries a way tell "always" from "never", not 40% from 60%. And the best
  of several wordings looks better than it is: that one got 1 of 4 when it was
  tried again.
- End a try where its answer is clear: a stop sequence where a file's text
  begins saves minutes on a local model.
- The next step is not the outcome. What passes here still needs a run; what
  fails here is not worth building.
