---
title: At high reasoning effort a model can spend its whole token cap thinking and answer nothing
tags: [llm, reasoning, tool-calling, agents]
added: 2026-12-05
updated: 2026-12-24
---

## Fact

With thinking on, reasoning tokens count against the same completion cap
(`max_tokens`) as the answer. Set `reasoning_effort` to "high" on a long task,
such as designing a structure through one big tool call, and a strong model
(GLM-5.4, measured) can think for all 16,000 tokens it was allowed. It then
stops at the cap with no content and no tool call. At "low" effort, the same
request returned the full tool call well inside the cap.

A small model needs no "high" for it. Asked for a file of 200 list items with
four rules for each, a 9B model whose thinking is only on or off drafted the
list in its thinking, went over every item again and counted by hand: 16,384
tokens, where the file itself is under 5,000. Turning thinking off traded one
runaway for another: it wrote the file at once, and that tool call ran to the
same cap. In a replay that could be read along, it picked words round after
round through the alphabet, and after line 186 only repeated earlier lines,
past the 240 asked for.

## Why it matters

The empty reply looks like the model chose to say nothing. An agent does
nothing, or retries at the same full cost and latency (minutes per try).
Raising the effort "for quality" makes the failure more likely, not less.

## How to apply

- Start interactive turns and tool-call work at low effort. Raise it only
  with a cap sized for the extra thinking, and measure first.
- Treat a reply that stopped at the length limit with empty content and no
  tool calls as a failure. Retry at lower effort, or with thinking off, never
  at the same settings.
- For a long list or table, ask for a part at a time, the file first, and leave
  the checking to a test or a script, in so many words. Each rule per item invites the model to
  check every item in its head.
- Log `usage.completion_tokens_details.reasoning_tokens` next to the
  completion tokens. When the two are equal, the answer was crowded out.
