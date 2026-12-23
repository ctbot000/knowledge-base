---
title: Ollama answers a tool call cut off by the length limit with an error, not with done_reason "length"
tags: [ollama, tool-calling, agent-design, local-inference]
added: 2026-12-23
sources:
  - https://github.com/ollama/ollama/issues/19493
  - https://github.com/ollama/ollama/blob/v0.40.22/llm/llama_server.go
---

## Fact

When `num_predict` or the end of the window stops an answer in the middle of
a tool call, `/api/chat` fails: HTTP 500, or, in a stream that has begun,
a last line in place of the final chunk:

```json
{"error":"llama-server returned invalid tool call arguments for \"Write\": unexpected end of JSON input"}
```

Lost with it are the half-written arguments, any whole call made earlier in
the same answer, and the token counts. The thinking and text streamed before
it have already arrived. It affects models whose calls llama-server parses
(`ollama show` prints `template source gguf_chat_template`), on the
OpenAI- and Anthropic-compatible endpoints too. Seen on 0.40.22.

## Why it matters

An agent loop takes it for a server failure, and either ends the turn or
sends the same request again, to fail the same way after the same minutes of
generation. Its own handling of a cut-off call, keyed on `length`, is never
reached.

## How to apply

- Match `invalid tool call arguments for "(name)": unexpected end of JSON
  input` and treat it as a `length` stop with a call to that tool. Leave
  other JSON errors as they are.
- Do not retry the request unchanged. Tell the model that the call was too
  long, and [what to send first](../agents/after-a-cut-off-call-say-what-to-send-first.md).
- Do not report 0 tokens for the answer: its counts are unknown.
