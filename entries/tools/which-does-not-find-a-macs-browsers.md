---
title: On a Mac `which google-chrome` finds nothing even with Chrome installed; look among the apps
tags: [macos, chrome, headless, agents, testing]
added: 2026-12-30
---

## Fact

`which` and `command -v` look for commands on the `PATH`. On Linux, installing a browser
puts one there (`google-chrome`, `chromium`, `firefox`). On a Mac a browser is an app
bundle, and its program lies inside the bundle, where neither of them looks.

## Why it matters

Coding agents check for a browser this way before they test a page. One model did so on
two different days, on a Mac with Chrome, reported that no browser was installed, and
handed over pages that nobody had opened. One had a fault that a single round of play
shows.

## How to apply

- List the apps: `ls -d /Applications/*.app ~/Applications/*.app | grep -iE
  'chrome|chromium|firefox|edge|brave|safari'`, or ask Spotlight:
  `mdfind "kMDItemCFBundleIdentifier == 'com.google.Chrome'"`.
- Run the program in the bundle, with a profile of its own, so that it leaves an open
  Chrome alone:

  ```sh
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless \
    --user-data-dir="$(mktemp -d)" --virtual-time-budget=95000 \
    --screenshot=page.png "file:///path/to/page.html"
  ```

  `--virtual-time-budget` turns the page's clock forward: a timer of 90 seconds is over
  at once. `--dump-dom` instead of `--screenshot` prints the page as it is then.
- Playwright finds it by itself: `chromium.launch({ channel: 'chrome' })`.
- Say in a project's instructions for agents where the browser is.
