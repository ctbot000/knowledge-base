---
title: A Z.ai GLM Coding Plan key works only on the coding endpoint; the general one answers 429 with code 1113
tags: [z-ai, glm, llm, api]
added: 2026-12-08
sources:
  - https://docs.z.ai/devpack/quick-start
  - https://docs.z.ai/api-reference/api-code
---

## Fact

Z.ai serves GLM's OpenAI-compatible API at two base URLs: the general
(pay-as-you-go) `https://api.z.ai/api/paas/v4` and the GLM Coding Plan's
`https://api.z.ai/api/coding/paas/v4`. Keys are not interchangeable. A Coding
Plan key sent to the general endpoint gets HTTP 429 with error code 1113,
"Insufficient balance or no resource package".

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
