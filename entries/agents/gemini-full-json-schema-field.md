---
title: Google's Gemini API refuses a whole request for one JSON Schema keyword in a tool's `parameters`, and takes the same schema in `parametersJsonSchema`
tags: [tool-calling, gemini, json-schema, agent-design]
added: 2027-01-01
sources:
  - https://generativelanguage.googleapis.com/$discovery/rest?version=v1beta
---

## Fact

In a function declaration, `parameters` is not JSON Schema but Google's own
`Schema`, with 22 words. Any other word fails the request with HTTP 400:
`Unknown name "additionalProperties" at 'tools[0].function_declarations[0].parameters':
Cannot find field.` So do `$schema`, `propertyNames`, `exclusiveMinimum` and
`const`. `parametersJsonSchema`, the field beside it, takes all five.

## Why it matters

Schema generators (zod, pydantic, MCP servers) write `$schema` and
`additionalProperties` into nearly every tool. One such tool among twenty is
enough, and the request fails whatever the model was asked. The model and the
key are not at fault, though the same agent works with every other API.

## How to apply

- Over Google's native API, put the schema into `parametersJsonSchema`, and
  leave `parameters` out: only one of the two is allowed.
- Where a library fills `parameters` for you, drop the words that `Schema` does
  not have, at every level. The list is in the discovery document above, under
  `schemas.Schema.properties`. Keep a property that is merely *named* like one
  of them.
- The harness still has to check the arguments against the full schema.
- To try a schema you need no key: a word that is refused gives the 400 above,
  and an accepted one an error about permission.
