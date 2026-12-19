---
title: A V8 optimizing compile that never ends freezes the page only later, at its next GC or navigation
tags: [chrome, v8, javascript, debugging, performance]
added: 2026-12-19
updated: 2026-12-20
sources:
  - https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/flags/flag-definitions.h
  - https://v8.dev/docs/turbofan
---

## Fact

V8 optimizes hot functions on a background thread. If such a compile loops
forever, the page keeps working until the main thread has to wait for that
thread, typically at a garbage collection or when the page goes away; then it
freezes ("Page Unresponsive"). On macOS, `sample <renderer pid>` shows it: the
main thread in `__psynch_cvwait` under JIT frames, and one
`ThreadPoolForegroundWorker` at 100% CPU inside Chrome.

## Why it matters

The JavaScript on the stack when the page froze is innocent: it only
allocated. A debugger that attaches to the page, or a probe that runs any
script in it, also freezes once a collection runs.

## How to apply

- To find the function: rerun with `--js-flags=--turbo-filter=-<name>`, which
  leaves one function out of the optimizing tier, one name at a time, and see
  which one stops the freeze. Candidate names come from `--trace-opt` output.
- Run these tests one after another. Parallel runs, and tracing such as
  `--trace-opt` itself, change the timing and can hide the hang.
- Making the compile synchronous (`--no-concurrent-osr`,
  `--no-concurrent-recompilation`) can make the hang vanish rather than
  repeat every time: then it is a race with the main thread. Reproduce with
  the concurrent default, and report the synchronous result as a clue.
- Old Chrome for Testing builds bound the versions that have it. Try each
  with and without the trigger flag: one version may turn on by default a
  tier that the next leaves off.
- Chrome tracing with category `disabled-by-default-v8.compile` shows a
  `V8.OptimizeBackground` event with no end, but does not name the function.
- A long-running loop in a very large function gets compiled mid-loop
  (on-stack replacement). Moving the loop into a function of its own changes
  what gets compiled, and is a workaround to measure, not assume.
