---
title: Small models take an empty tool result for success, so a tool that runs their scripts must say in words what did not run
tags: [agent-design, llm, tools, testing]
added: 2026-12-28
---

## Fact

Asked for a script to run in a page or a console, small models often write one
that ends before it does anything: the whole in an async function that nobody
waits for, in a `DOMContentLoaded` listener after the page has loaded, in a
timer, with a missing `await`, or as a function that is defined and never
called. The tool then answers `{}` or nothing at all, and the model reads that
as "no problems": "The game works functionally", it said of a game that did not
react to an answer.

## Why it matters

A silent result is worse than an error. The model repairs a script that failed,
and builds on one that seemed to pass. The tool looks as if it had been used.

## How to apply

- Wait for more than the script's last line: await a promise it ends in, and
  give it a `setTimeout` and a set of actions that count what is still to be
  done. Then wait a few seconds for those.
- Answer in words: "The script returned nothing." "It returned before it was
  done: some of its steps were in timers, or had no await." "It defines run, and
  never calls it, so nothing in it ran."
- Look at the script's text for these shapes. A few regular expressions find
  them, and a hint that is missing costs only what it cost before.
- Give the script enough time for the thing it tests. With 15 seconds allowed
  and a game of 60, a model spent nine steps on making the clock run faster.
