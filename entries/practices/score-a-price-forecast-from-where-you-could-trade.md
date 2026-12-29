---
title: A price forecast can be right about the close and still earn nothing, because the opening already has it
tags: [finance, forecasting, backtesting]
added: 2026-12-29
---

## Fact

Measured from one close to the next, the move of a market abroad overnight tells the next
day's direction in Korea about 57% of the time against 51% for always guessing the usual one.
Nearly all of that is in the opening price. From the opening to the close the link is gone, or
slightly reversed.

## Why it matters

A backtest that buys at the previous close trades on news that came out after it. It shows a
large profit that cannot be had, while the same signals filled at the next opening lose
money once fees and taxes are paid.

## How to apply

- For every signal write down when its last input became known, and fill at the first price
  after that: usually the next opening.
- Report the forecast's accuracy and the result of trading on it separately. One can be real
  without the other.
- Compare with just holding, and with fees: a daily signal changes sides about 120 times a
  year, so 0.1% to 0.2% a trade decides the result.
- Companies picked because they are large today make "just holding" look better than it was.
