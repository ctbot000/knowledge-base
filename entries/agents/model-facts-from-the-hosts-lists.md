---
title: OpenRouter's public model list says which models can run an agent, and models.dev says it for hosts that list bare names
tags: [llm, agents, openrouter, model-choice]
added: 2027-01-01
updated: 2027-01-02
sources:
  - https://openrouter.ai/api/v1/models
  - https://models.dev/api.json
  - https://openrouter.ai/docs/api/api-reference/endpoints/list-all-endpoints-for-a-model
---

## Fact

`GET https://openrouter.ai/api/v1/models` needs no key and gives each model's
window, prices, output types, tool support and end date. Other hosts say less:
NVIDIA lists bare names, Google and Z.ai want a key first. For those,
`https://models.dev/api.json`, an open catalogue sorted by host, has the same
facts.

## Why it matters

A table of models kept by hand is out of date within weeks. But a list taken
as it comes offers models that cannot do the work, or at a wrong price.

## How to apply

- Keep what has `tools` in `supported_parameters` and `text` in
  `architecture.output_modalities`. Of 489 entries 54 had no tools.
- Check `endpoints`, where it is there: 92 entries answered only in batches
  (`/api/v1/batches`).
- Prices are strings in dollars per token; models.dev has numbers in dollars
  per million. `"-1"` means a router, whose price depends on the model it
  picks. The answer says what it cost, in `usage.cost`.
- A price of 0 is not always a free model. Kilo, which uses the same format,
  lists some at 0 that still want a key, and says so in `isFree`.
- A catalogue and its host can disagree. Ask the host's own list when you have
  a key, and send the key to that host alone. Even that can be short: Z.ai
  names 13 models and answers for more.
- Listed is not the same as up. Of 14 free models at one gateway, three
  answered 503, one of them for most of a day. `GET …/models/<id>/endpoints`,
  at OpenRouter and at Kilo, has a `status` for each server behind a model,
  without a key: 0 is well, and below 0 is trouble. Ask it before a long job.
