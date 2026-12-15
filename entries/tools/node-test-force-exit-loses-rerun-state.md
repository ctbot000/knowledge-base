---
title: node --test-force-exit stops --test-rerun-failures from writing its state file, so every "rerun" runs everything
tags: [node, testing, flaky-tests, ci]
added: 2026-12-15
sources:
  - https://nodejs.org/api/cli.html#--test-force-exit
  - https://nodejs.org/api/cli.html#--test-rerun-failures
---

## Fact

With `--test-force-exit`, `node --test` exits once the `--test-reporter`
destinations have finished, before the separate reporter behind
`--test-rerun-failures=<file>` writes its state file. The file is never
written, and the next run with it silently runs every test again. Seen on
Node 26.11; main had the same code paths in December 2026.

## Why it matters

A retry meant for one flaky test reruns the whole file or shard: minutes
instead of seconds. And every other flaky test in it gets another chance to
fail, so the retry can fail on a different test than the first run did.

## How to apply

- Check: run a failing file once with your exact flags and look for the
  state file. With `--test-force-exit` it is missing.
- When the suite needs `--test-force-exit` (a browser or server left
  open), rerun by name instead. Pass one `--test-name-pattern=^<name>$` per
  failed test, regex-escaped, taking the names from the spec reporter's
  closing `✖ failing tests:` list.
- A failure outside any test is listed under the file's own path, not a
  test name. That covers a crash, `process.exit`, or an error after the
  tests; a failed `after` hook gives the absolute path. No name picks it
  out, so rerun that file whole.
- Guard the rerun. A pattern that matches nothing makes node report the file
  itself as one passing test (`ℹ tests 1`, `ℹ pass 1`). So count a test as
  rerun only if its own `✔`/`✖` line appears; otherwise fail it.
- A by-name rerun counts only the tests it picked. Add its passes to the
  first run's totals; don't replace the totals with it.
