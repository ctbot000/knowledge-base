---
title: After a script clicks a link, the old page runs on for a moment, and the script's next step looks for the new page in it
tags: [devtools-protocol, chromium, automation, testing, navigation]
added: 2026-12-29
sources:
  - https://chromedevtools.github.io/devtools-protocol/tot/Page/#event-frameRequestedNavigation
---

## Fact

A click on a link, or a form that is sent, only requests a navigation. The old page
stays until the new one is committed, some milliseconds later, and a script that was
evaluated in it goes on. So the same script ends in one of two ways. A step that comes
at once fails in the old page, with an element that is missing or null. One that waits
ends with *"Inspected target navigated or closed"*.

The DevTools protocol tells the first from a real failure. `Page.frameRequestedNavigation`
is sent before the script can go on, so it always arrives before the answer of the
`Runtime.evaluate` that failed. `Page.frameNavigated` comes after it.

## Why it matters

A runner that takes either end for a fault of the page raises a false alarm for a link
that works. One that only knows the second end still raises it for scripts that are
quick.

## How to apply

- Note `frameRequestedNavigation` for the main frame with `disposition: 'currentTab'`,
  and clear it at the next `frameNavigated`. A script that fails in between, on a page
  that then does go, was left behind.
- It says nothing for a `#fragment`, for `pushState` or for a link whose listener called
  `preventDefault()`. A form counts even if the script fails in the same task.
- `history.back()` is not requested by the page: there only the experimental
  `frameStartedNavigating` comes in time.
- A form without `preventDefault()` in its submit handler navigates to its own page, and
  everything the script did there is gone. That one is worth reporting.
