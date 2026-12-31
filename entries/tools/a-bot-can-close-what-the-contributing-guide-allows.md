---
title: Before you open a pull request in someone else's project, read its workflows too, because a bot can close what the contributing guide allows
tags: [github, open-source, pull-requests]
added: 2026-12-31
sources:
  - https://github.com/pydantic/pydantic-ai/blob/main/.github/scripts/pr_guard.sh
  - https://pydantic.dev/docs/ai/project/contributing/
---

## Fact

Projects enforce their contribution rules with workflows, and these can be
stricter than the guide. Pydantic AI's guide invites "obvious one-line fixes"
without an issue. Its PR Guard still closes every outside pull request that
changes code, within about ten minutes, unless it links an open issue that is
assigned to the author, or that the author filed and a maintainer has answered.
Drafts and changes to documentation only are exempt.

## Why it matters

A fix that is written and tested is closed before anyone reads it, and stays
visible as a closed pull request under the author's name.

## How to apply

- Before you write the fix, search `.github/` for `pr close`, `state: closed` and
  `guard`, and read the bot comments on a few outside pull requests that were
  closed lately.
- When an issue has to come first, file it with a small reproduction and a link
  to the branch with the finished fix. Open the pull request after a maintainer
  has responded, with `Closes #N` in its text.
