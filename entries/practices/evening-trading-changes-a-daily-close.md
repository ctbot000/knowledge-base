---
title: When an exchange adds evening trading, a feed's daily close can turn into the evening's last price
tags: [market-data, finance, data-quality]
added: 2026-12-29
sources:
  - https://www.dailian.co.kr/news/view/1689413
---

## Fact

Korea's exchange began trading from 16:00 to 20:00 on 14 September 2026. From that day the
daily bars of one large Korean finance feed end at the 20:00 price instead of the official
close of 15:30, with no field that says so. Bars of earlier days still end at the close.
The latest price turns into the evening's too, and the market is still given as open.

## Why it matters

The series changes meaning on one day without a gap or an error. Returns, stops, profit
and any forecast scored against "the close" then use a price that nobody calls the close,
and a model trained on the older bars is tested on something else.

## How to apply

- Compare a few recent daily closes with the official ones, and again after an exchange
  changes its hours. A match on old days says nothing about new ones.
- Rebuild the close from intraday bars: the bar that starts at the closing auction opens at
  the official close. Take the auction's time from a trading calendar, because on some days
  the session is moved (in Korea by an hour on the college entrance exam day).
- Intraday history is often only days long, so store the corrected close when the day ends.
- Fetch today's bar only once the closing auction has settled, and keep evening prices out of
  anything that is said to trade in regular hours.
- Go by the calendar, not by the feed's status, for whether the market is open.
- Do not take a quote's time for the time of a trade. A stock that nobody has traded that day
  can come with the last close and the current time, so check the day's volume as well.
