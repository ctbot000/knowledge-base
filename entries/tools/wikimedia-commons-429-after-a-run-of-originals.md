---
title: Wikimedia Commons answers 429 for ten minutes after a run of original files, unless there is a pause of about 50 seconds between them
tags: [http, rate-limits, wikimedia, downloads]
added: 2026-12-23
sources:
  - https://wikitech.wikimedia.org/wiki/Robot_policy
---

## Fact

`upload.wikimedia.org` limits how many original files one client without an
account may fetch, by number and not only by speed. At one file every 30 seconds
the 18th was refused with status 429 and `Retry-After: 600`. At one every 48
seconds, twelve in a row went through (files of 0.3 to 8 MB, one connection,
December 2026).

## Why it matters

The published limits (two connections, 25 Mbps) are far higher, so a polite
script still fails half-way. One that retries at once only keeps being refused.

## How to apply

- One connection, a pause of 45 to 50 seconds after each original, an honest
  `User-Agent`.
- On 429 or 503 wait for `Retry-After` plus a few seconds, then go on more slowly.
- Keep what has arrived, and compare it with the `sha1` that the API gives
  (`prop=imageinfo&iiprop=url|sha1|size|extmetadata`).
- One API request takes up to 50 titles, so read authors and licences there
  instead of opening each file page.
