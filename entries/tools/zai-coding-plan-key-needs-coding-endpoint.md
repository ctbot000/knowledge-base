---
title: A Z.ai GLM Coding Plan key works only on the coding endpoint; the general one answers 429 with code 1113
tags: [z-ai, glm, llm, api]
added: 2026-12-08
updated: 2026-12-22
sources:
  - https://docs.z.ai/devpack/quick-start
  - https://docs.z.ai/api-reference/api-code
---

## Fact

Z.ai serves GLM's OpenAI-compatible API at two base URLs: the general
(pay-as-you-go) `https://api.z.ai/api/paas/v4` and the GLM Coding Plan's
`https://api.z.ai/api/coding/paas/v4`. Keys are not interchangeable. A Coding
Plan key sent to the general endpoint gets HTTP 429 with error code 1113,
"Insufficient balance or no resource package". The coding endpoint gives the
same code when no plan covers the key any more, as it did for a key that had
worked there six days before.

## Why it matters

A 429 reads as rate limiting, so retry logic backs off and tries again
forever; the message reads as an empty wallet, so people top up an account
that was never the problem. Nothing says "wrong endpoint".

## How to apply

- With a Coding Plan key, use the coding base URL (and
  `https://api.z.ai/api/anthropic` for Anthropic-format tools such as Claude
  Code).
- When you cannot know which kind of key you were given, probe both base URLs
  with a one-token request and keep the one that answers 200.
- Treat code 1113 as a non-retryable configuration error, not a 429 to wait out.
- If you remember which endpoint a key works on, forget it on a 1113: after
  a plan ends, the same account may work on the other one.
- The plan has 429s of its own that a retry in seconds cannot clear: 1309
  (expired), 1308, 1310 and 1316 to 1321 (a limit for hours or days; the
  message says when it resets). Only 1302 and 1305 are the ordinary
  "slow down".
