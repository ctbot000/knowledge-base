---
title: An agent loop that rebuilds tool calls from the fields it knows loses Gemini's thought signature, and its next request fails
tags: [agent-design, tool-calling, gemini, openai-api]
added: 2026-12-25
sources:
  - https://ai.google.dev/gemini-api/docs/thought-signatures
  - https://github.com/HolboxAI/covexcode/issues/145
---

## Fact

Over Google's OpenAI-compatible API, Gemini 3 and later put a signature on
the tool calls they make (of parallel calls, on the first):
`extra_content.google.thought_signature`, beside `id` and `function`. The
next request must return it on the same call, or the API answers 400,
"missing a thought_signature".

Many agent loops keep only the id, name and arguments of a streamed call and
write a new call from them for the history. The signature is gone, without an
error at that point.

## Why it matters

The first request succeeds and a chat without tools works, so the model looks
supported. Every task then dies right after its first tool call. "Speaks the
OpenAI format" is not enough to know that a model works in an agent.

## How to apply

- Keep the fields of a tool call you do not know, as opaque JSON, and send
  them back unchanged. Read them from the stream's deltas too.
- Save them with the conversation, or a resumed session fails the same way.
- Send them only to the provider that made them: another one may refuse them.
- For a call Gemini did not make, such as history from another model, Google
  documents a stand-in value: `skip_thought_signature_validator`.
- Test a new provider with two requests, the second carrying a tool result,
  and look at what the second one sends.
