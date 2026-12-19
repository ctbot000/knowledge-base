---
title: GitHub Pages answers 429 to one address fetching too much, and an unbundled module site then fails to start
tags: [github-pages, http, javascript, testing, automation]
added: 2026-12-19
sources:
  - https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
  - https://html.spec.whatwg.org/multipage/webappapis.html#fetching-scripts
---

## Fact

GitHub Pages rate-limits by client: past its limit it answers `429 Too Many
Requests` with an HTML body. A site loaded as hundreds of separate ES modules
gets there quickly when the cache is bypassed, for instance by automated
reload tests in fresh browser profiles. Every module in a static import graph
must load, so a single 429 stops the whole app from running, with no hang and
no busy CPU, only a blank page.

## Why it matters

Load tests against the live site can look like an intermittent "the app never
starts" bug, and the limit applies to the whole address: everyone behind the
same router gets the 429s too until it expires.

## How to apply

- Run repeated load tests against a local static server serving the same
  files, and keep a browser profile (and its HTTP cache) between loads.
- When a load stalls, check the network log for status 429 before chasing
  anything else.
