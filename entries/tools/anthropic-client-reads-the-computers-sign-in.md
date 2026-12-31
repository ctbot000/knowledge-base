---
title: An Anthropic SDK client reads the sign-in of the computer when it is created, so tests need ANTHROPIC_CONFIG_DIR set to an empty folder
tags: [anthropic, sdk, testing, credentials, python]
added: 2026-12-31
sources:
  - https://github.com/anthropics/anthropic-sdk-python/blob/main/src/anthropic/lib/credentials/_constants.py
---

## Fact

Without an API key, `anthropic.Anthropic()` doesn't fail: it looks for the
profile that `ant auth login` saved in the home folder and uses that. With a key
from the environment, it still reads the folder, to warn that the key hides the
profile (seen in anthropic 1.15).

## Why it matters

A test that counts on "no key, so no request" can reach the real API on a
computer that is signed in, and bill that account. And a suite that forbids
blocking calls in async code passes in CI and fails there, in every test that
creates a client.

## How to apply

- Set `ANTHROPIC_CONFIG_DIR` to an empty folder for the test run. A client
  without a key then raises `CredentialsError`.
- Unset `ANTHROPIC_PROFILE` and `ANTHROPIC_AUTH_TOKEN` as well.
- If many tests of someone else's project fail only on your computer, compare
  with an unchanged checkout first, then look for files read from the home
  folder.
