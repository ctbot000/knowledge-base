---
title: An agent checks a timed feature by its first second and calls it done; let it skip the time, and tell it that a clock still runs
tags: [agents, llm, testing, agent-design, tools]
added: 2027-01-02
---

## Fact

Three coding agents each built a small game with a timed round, and each opened it in
a browser. With the last step of its script, each began the round, read "90 seconds
left" and reported the game as checked. One game was wrong after the end: another
level started a round without a clock, which never ended.

With a browser tool whose scripts can move the page's clock, and whose answer says
when one is still running, four of six new tries of one of these models saw the
end, three of them without the hint. One found a slip there.

## Why it matters

A start that works looks like proof. And the agent often cannot do better: a script
that may run for 90 seconds cannot wait for a round of 90. What goes wrong after an
end (a flag that stays, a stopped clock, an old question) is in no unit test, either.

## How to apply

- Give the tool a way to skip time, name it in the tool's description, and give an
  example there. For a page, see
  [Chromium's virtual time](../tools/chromium-virtual-time-moves-a-live-page.md).
- Count the repeating timers that a script started and left. If there are any, say so
  in the result, with the call to make, and "then use the page once more".
- One of six ignored the hint. So tell the person, too: nobody has seen the end.
- In a review, go past the end yourself: let the time run out, then press every
  other button once.
