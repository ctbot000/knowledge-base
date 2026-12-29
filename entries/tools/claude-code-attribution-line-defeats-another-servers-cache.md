---
title: Claude Code's first system line changes with your first message, so another model's server reads all its instructions anew for each task
tags: [claude-code, agent-sdk, local-inference, prompt-cache]
added: 2026-12-29
sources:
  - https://code.claude.com/docs/en/llm-gateway-protocol
  - https://code.claude.com/docs/en/env-vars
---

## Fact

Claude Code begins its system prompt with a line such as
`x-anthropic-billing-header: cc_version=2.1.358.a8f; cc_entrypoint=sdk-ts;`. The
end of the version is a fingerprint that depends on the first message: the same
message gives the same line, another task another one. `api.anthropic.com` takes the
line out. Any other server gets it as part of the prompt, and can reuse what it has
read only up to the first difference: some 11,000 tokens of instructions and tools
behind that line are read again for each new task.
`CLAUDE_CODE_ATTRIBUTION_HEADER=0` leaves it out.

Measured in llama.cpp, with a 28B model that reads 150 tokens a second: a second
conversation began after 81 s with the line and after 17 s without it. A small task
took 151 s and 83 s, with the same four requests.

## Why it matters

Within a conversation the cache works (since v2.1.181; before, the line changed with
every request), and so it does in a test that repeats one prompt. Nothing looks
broken. Each session on a local model just begins with a minute of silence, which is
easily taken for the price of a long prompt.

## How to apply

- Set it to `0` wherever `ANTHROPIC_BASE_URL` points at a server of your own.
- Check with the first answer of a second session with another task:
  `cache_read_input_tokens` of 0 means that the two prompts differ near the start.
- Then look for the next difference. `Read` names its own token limit in its
  description, so two sessions with different windows part there.
- A model with sliding-window attention resumes only at a saved checkpoint, so a few
  thousand tokens are read again all the same.
