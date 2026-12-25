---
title: Claude Code runs a Claude model newer than itself, but with a generic prompt, and says so only on stderr
tags: [claude-code, agent-sdk, models, upgrades]
added: 2026-12-25
sources:
  - https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
---

## Fact

Claude Code, and the Agent SDK that bundles it, passes on a model id it does
not know, and the run succeeds. But the model gets a generic system prompt
instead of its own, and behind another base URL an output limit of 32,000
tokens. The only sign is `[claude-code:unrecognized_model]` on stderr.

Seen with Opus 5.6 and Sonnet 5.6, which 2.1.354 added: 2.1.337 gave both the
same prompt, 2.1.358 gives each its own. On Anthropic's own API the output
limit was right (128,000) in both versions.

## Why it matters

A new model seems to need no upgrade, because everything works. A comparison
of models, or of one model in two harnesses, then measures the wrong prompt,
with no error to point at it.

## How to apply

- Before moving to a new model, find the release that added it in Claude
  Code's changelog, and upgrade to that one or later. Agent SDK 0.3.N bundles
  Claude Code 2.1.N.
- In an app on the Agent SDK, pass a `stderr` callback to `query()` and look
  for that line.
