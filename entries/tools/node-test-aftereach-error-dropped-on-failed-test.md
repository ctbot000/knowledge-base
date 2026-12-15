---
title: node:test throws away an afterEach hook's error when the test has already failed
tags: [node, testing, debugging]
added: 2026-12-15
sources:
  - https://nodejs.org/api/test.html#aftereachfn-options
  - https://github.com/nodejs/node/blob/main/lib/internal/test_runner/test.js
---

## Fact

A failing test still runs its `afterEach` hooks, but an error they throw is
caught and dropped (`catch { /* test is already failing, let's ignore the
error */ }` in the runner's source). Only the test's own error is reported.
On a test that passed, the hook's error fails it as usual. Seen on Node
26.11; main had the same code in December 2026.

## Why it matters

An `afterEach` that throws what it collected, such as a browser page's
errors, a server's unhandled rejections or leaked handles, reports it only
on tests that passed. On the failing test, where it would explain the
failure, nothing appears, and the failure looks as if nothing else went
wrong.

## How to apply

- Put the diagnostics into the failing test's own error. Catch it in the
  test, append what was collected to `error.message`, and rethrow.
- Or print them from the hook instead of throwing. `t.diagnostic()` and
  `console.error()` in `afterEach` both still show up for a failed test.
- Check: a test that throws, with an `afterEach` that throws too. The
  output names only the test's error.
