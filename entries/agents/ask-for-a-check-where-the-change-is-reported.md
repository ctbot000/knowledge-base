---
title: Ask an agent to check its work in the result of the change; asked near the end of its turn, it does the rest of its list instead
tags: [agent-design, llm, testing, tools]
added: 2026-12-28
updated: 2026-12-29
---

## Fact

A loop that wants the model to check what it made (open the page, run the
program) has to ask in the tool result that reports the change: "Created
game.html. Nobody has opened it since this change. As soon as all its files are
written, open it with …". Two local models, a 9B and a 35B mixture of experts,
then opened their page in 30 turns of 30. With the same tool and the same
request a few steps before the turn's limit, they did so in 1 of 4. They went on
with their own list instead: a menu entry, a stylesheet, a test page.

## Why it matters

Giving a model the tool, and a line in its description that says when to use it,
changes little by itself. The pages that nobody opened were broken, and the
closing summaries did not say so. A check needs steps after it: opened in the
last step but one, a page showed its fault and left no step to mend it, and one
model named the cause of a fault with its very last request.

## How to apply

- Keep a list of what was changed and not checked since. A change to a file that
  the page loads puts the page back on it; so may a shell command.
- Ask once per change, in its result. Ask again when the model calls the work
  done, and take no for an answer, since some pages need a server.
- Name the file and the fault. "Check your work" with a few steps left got a page
  that had failed twice reported as loading. "When you last opened game.html, it
  had 1 error. Before anything else that is left, fix it, and open it again" got a
  30B model to do so 2 times of 2, and 4 of 4 when it had called the work done (a
  failed page, tests that nobody had run).
- Say so when a check only looked: "This opened the page and did not use it."
  Without that, a model read the start screen and called the game working. With
  it, it typed an answer, and saw that nothing happened.
- What nobody checked, or what failed its last check, tell the user in the loop's
  words, not only in the model's. A 9B model whose own test had failed four times
  in a row, with the score at 0, reported that "streak and stats update".
