---
title: Reset a count of failures in a row when something succeeds, not when the next attempt starts
tags: [reliability, retries, job-queue, testing]
added: 2026-12-31
---

## Fact

A job that is given up after N failures in a row needs a counter that survives
the attempts. When starting an attempt also resets it, often inside a general
"state = running" update, it never gets past one, and a job that always fails is
tried forever.

## Why it matters

Each attempt looks right in the log, and a test with one failure and then a
success passes. The limit is there in the code and never reached, while the job
blocks the queue or spends money on every try.

## How to apply

- Reset the counter where progress is proven: the first answer that came in, the
  first item that was processed.
- Test the limit itself: make every attempt fail, and expect the job to be given
  up after exactly N.
