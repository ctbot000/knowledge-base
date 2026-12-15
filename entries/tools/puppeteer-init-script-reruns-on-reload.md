---
title: Puppeteer's evaluateOnNewDocument runs again on every reload, so state it seeds replaces what the page saved
tags: [testing, automation, puppeteer, playwright]
added: 2026-12-16
sources:
  - https://pptr.dev/api/puppeteer.page.evaluateonnewdocument
  - https://pptr.dev/api/puppeteer.page.removescripttoevaluateonnewdocument
  - https://playwright.dev/docs/api/class-page#page-add-init-script
---

## Fact

A script added with `page.evaluateOnNewDocument` runs before the page's own
scripts in every document the page loads: after each navigation, and after
each `page.reload()`. Playwright's `page.addInitScript` does the same. An
init script that writes a test fixture into `localStorage` writes it again
on reload, over whatever the page saved in between.

## Why it matters

A test that reloads to prove that something was saved checks the fixture
instead. The page comes back from the seed, the saved state is gone, and the
test fails on a feature that works, with nothing to say the init script ran
again. A coding agent that writes such a test and never runs it hands over a
red test for working code.

## How to apply

- Seed only what is missing: `if (localStorage.getItem(key) === null) …`.
- Or take the script away once the first load is done: Puppeteer's
  `evaluateOnNewDocument` returns `{ identifier }`, for
  `page.removeScriptToEvaluateOnNewDocument(identifier)`.
- Or check persistence from a new page in the same browser context, one
  opened without the seeding script.
