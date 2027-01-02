---
title: Grades from 1 to 5 cannot rank agents' work; points taken for each fault can
tags: [agents, evaluation, benchmarks, scoring]
added: 2027-01-02
---

## Fact

Two grades from 1 to 5, one for the model and one for the harness, were the same pair
for 8 of 24 runs of coding agents, three of them in one race. Scored again by their
faults, each at a price, the only tie left within a race was between two that had
nothing to show. No run passed one with a better grade.

## Why it matters

A grade sums up a judgment nobody can look into. Two reviewers, or one a week later,
give another, and the top grade holds everything from "a typo" to "one button hangs".
A finer scale alone (1 to 100) only makes the guess look exact.

## How to apply

- Begin at 100. Ask two things of each fault: what does it do (looks wrong, misleads, a
  part fails, a main part fails), and how often (under a tenth, up to half, more)? Each
  step doubles the price: 1, 2, 4 up to 32, then 64 for "nothing to use".
- Keep the faults as data, each with its kind and a sentence, and compute the rest. Place
  a new one like the one most similar to it.
- Check against the old grades. Where a run passes one with a better grade, one of the two
  is wrong; find out which.
- Say how sure a place is. Judge each fault one step milder or harsher, each a quarter of
  the time, and work out how often the order holds. Sums of points have few values, so
  this is exact, without drawing at random. A lead of 92.0 to 91.3 held in 60 of 100.
- One run gives no rank. The same model and prompt scored from 80 to 95 in six runs, and
  one day with the server asleep took 18 points off an average of four.
- Compare averages by sums of whole points. Averages of scores that were divided already
  differed in the last digit in a third of true ties, and then no tie-break runs.
