---
title: performance.getEntriesByType('resource') stops recording at 250 entries by default
tags: [web, browser, automation, testing]
added: 2026-12-19
sources:
  - https://developer.mozilla.org/en-US/docs/Web/API/Performance/setResourceTimingBufferSize
  - https://www.w3.org/TR/resource-timing/
---

## Fact

The Resource Timing buffer holds 250 entries unless the page raises it with
`performance.setResourceTimingBufferSize()`. Once it is full, later requests
still load but are not added: a `resourcetimingbufferfull` event fires and the
list stays at 250.

## Why it matters

A page built from unbundled ES modules can pass 250 requests while it loads.
A check that scans the list for failures ("no entry with `responseStatus` of
400 or more") then covers only the first 250 and passes vacuously, and a
request made later, such as a fetch at startup, is simply absent, as if it
was never sent.

## How to apply

- Treat a length of exactly 250 as a cut-off list, not a count.
- Raise the limit before load (`setResourceTimingBufferSize`, from an init
  script in automation), or read requests from the automation tool's network
  log or the DevTools protocol instead.
