---
title: node --test with a name pattern that matches nothing passes, counting the file as one test
tags: [node, testing, node-test]
added: 2026-11-29
---

## Fact

`node --test --test-name-pattern=<pattern> some.test.js` exits 0 when no
test title matches. Under the default process isolation the file itself is
reported as one passing test (`✔ some.test.js`, `tests 1`, `pass 1`), so the
summary looks like a real run. With `--test-isolation=none` the tests run in
the runner's own process and the summary says `tests 0`. Seen on Node 26.

## Why it matters

A misspelled or outdated test name, or a pattern with unescaped regex
characters (`(`, `.`, `?`), runs nothing and still reports success. Anything
that trusts the exit code or the pass count — an agent told to run "the test
for what you changed", a retry script rerunning failed tests by name, a CI
step targeting one test — takes the empty run for a green one.

## How to apply

- When running tests by name, add `--test-isolation=none` and treat a
  `tests 0` summary (`ℹ tests 0` in the spec reporter, `# tests 0` in TAP) as
  a failure: nothing ran.
- Escape the name before passing it: the pattern is a regular expression,
  and a leading `/` makes it a `/regex/flags` literal.
- As with any run, add `--test-force-exit`, so a file's leftover handles
  cannot keep it open.
