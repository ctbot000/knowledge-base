---
title: A Puppeteer script killed by SIGALRM or SIGKILL leaves its Chrome running
tags: [puppeteer, chrome, signals, testing]
added: 2027-01-01
sources:
  - https://pptr.dev/api/puppeteer.launchoptions
---

## Fact

Puppeteer closes the browser it launched on SIGINT, SIGTERM and SIGHUP only
(`handleSIGINT`, `handleSIGTERM`, `handleSIGHUP`). Killed any other way, the
script goes and its Chrome stays, with its GPU and renderer processes (checked
with 25.12.0). On SIGTERM it is the other way round: the browser closes, and the
script runs on until something else ends it.

## Why it matters

macOS has no `timeout` command, and the usual stand-in,
`perl -e 'alarm shift; exec @ARGV' 60 node script.mjs`, ends the script with
SIGALRM. Each run that is cut short leaves a headless browser behind, still
drawing. They slow down whatever is measured next, and nothing on screen shows
it.

## How to apply

- Put the time limit inside the script: a timer that awaits `browser.close()`
  and then calls `process.exit(1)`.
- Close the browser on `uncaughtException` and `unhandledRejection` too.
- For a limit from outside, send SIGTERM, wait, and only then SIGKILL.
- After a run was cut short, look for headless browsers whose parent is
  process 1, and check that they are yours before ending them.
