---
title: An agent's search tool should read its query as a regular expression
tags: [agents, llm, tools, agent-design, search]
added: 2026-12-04
---

## Fact

LLMs write search queries in regex syntax by habit: `a|b` for either name,
`toast\(` for a call. Given a search tool that matches the text as written
unless a flag says otherwise, a model kept sending patterns without the flag.
About a third of its searches on one task found nothing, even though the tool
description and the no-match message both explained the flag.

## Why it matters

An empty result reads as "it does not exist". The agent then reads whole files
to find what one search would have shown, or builds on the wrong conclusion,
and each miss costs a step.

## How to apply

- Treat the query as a regular expression by default, as ripgrep and
  `git grep -P` do. Offer an `exact` flag for the rarer literal search.
- Fall back to the literal text when the query has regex metacharacters and is
  not a valid pattern (`foo(`), or is valid but matches nothing (`a + b`). Say
  in the result that the fallback was used.
- Offer lines after each match (`-A`), so the agent can see a function body
  without reading the file. To tell match lines from context lines in
  `git grep` output, use `--heading`, where they read `N:text` and `N-text`.
  `-z` replaces both separators with NUL.
