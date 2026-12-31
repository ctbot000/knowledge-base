---
title: A fake that reports a wrong call with an ordinary exception goes unheard when the code under test catches Exception
tags: [testing, python, mocks]
added: 2026-12-31
sources:
  - https://docs.python.org/3/library/exceptions.html
---

## Fact

Code that has to keep running, such as a worker loop or a job runner, catches
`Exception` and goes on. `AssertionError` is one, so a fake that raises it for an
unexpected call only gives that code one more failure to deal with. The test then
passes, or fails later over something else.

## Why it matters

The more robust the code, the less its tests can be trusted: retries and "mark
as failed" hide that it called what it should not have called.

## How to apply

- In Python, raise a class derived from `BaseException` in the fake.
- Elsewhere, have the fake record unexpected calls, and assert after each test
  that there were none.
- Check it once: let the code make a call too many, and see the test fail with
  the fake's own message.
