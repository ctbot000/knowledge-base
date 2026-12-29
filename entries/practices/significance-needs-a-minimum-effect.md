---
title: On thousands of samples a significance test also flags differences too small to matter
tags: [statistics, evaluation, forecasting]
added: 2026-12-29
---

## Fact

The standard error shrinks with the square root of the sample, so with a few thousand paired
results a loss of a few hundredths of a percent passes a 99% test. "Significantly worse" then
means "measurably worse", not "worse in a way anyone would notice".

## Why it matters

A page or a report that turns such a test into "better" or "worse" says something false to its
reader, and a model gets rejected or chosen over a difference below rounding.

## How to apply

- Give a verdict only when both hold: the difference is significant, and its size is above a
  threshold fixed beforehand, such as 0.5% of the baseline's error or one point of accuracy.
- Otherwise say "no different", and show the two numbers.
- Results that overlap (forecasts of 20 days made every day) are right and wrong together.
  Use a variance that allows for it, such as Newey-West with at least 19 lags, or the test
  sees far more evidence than there is.
- Count the comparisons: 100 of them at 99% are expected to give one false verdict.
