---
title: A test stub that overrides one method of a working fake stops holding when the code calls another method
tags: [testing, mocks]
added: 2026-11-29
---

## Fact

A stub built by spreading a working fake and overriding one method, such as
`{ ...scriptedModel(), chat: () => new Promise(() => {}) }` to mean "the model
never answers", holds only while the code under test calls that method. When
the code moves to another method (`act` instead of `chat`), the stub's
inherited working method answers at once, and the test's premise is gone with
no error.

## Why it matters

The test does not fail outright. It races. Anything it checks "while still
busy" now passes or fails by timing, and shows up as an intermittent failure
some time after the refactor, in someone else's run.

## How to apply

- Build "never answers" or "always fails" stubs so that every method behaves
  that way, for example a `Proxy` whose every property is a function returning
  a never-settling promise, rather than overriding one method of a working
  fake.
- Or have the stub record which methods were called, and assert that the one
  being blocked was the one used.
- When changing which method of a dependency the code calls, search the tests
  for stubs that override the old method.
