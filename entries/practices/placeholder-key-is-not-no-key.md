---
title: A placeholder API key is not the same as no key; a server that takes anonymous requests can answer it with 401
tags: [http, authentication, openai-api, api]
added: 2026-12-25
updated: 2026-12-31
sources:
  - https://docs.github.com/en/rest/authentication/authenticating-to-the-rest-api
---

## Fact

Some APIs serve requests without credentials but check any credential they
are given. `https://api.github.com/repos/nodejs/node` answers 200 with no
`Authorization` header and 401 with `Authorization: Bearer none`. An LLM
gateway with free anonymous models did the same.

## Why it matters

The OpenAI SDK insists on a key, so clients pass a filler such as `none`,
which local model servers ignore. Pointed at a gateway that needs no key, the
same client reports a rejected key, and the user goes looking for a key that
was never needed.

## How to apply

- With no key set, leave the header out. In the OpenAI SDK for Node, keep the
  filler and pass `defaultHeaders: { Authorization: null }`.
- In Anthropic's, keep the filler too, with
  `defaultHeaders: { 'x-api-key': null, authorization: null }`. With
  `apiKey: null` instead, it looks for a sign-in saved on the computer.
- An empty key (`Authorization: Bearer `) is refused as well, so a script
  should add the header only when its variable has a value.
- When a public endpoint answers 401, try it once without the header.
