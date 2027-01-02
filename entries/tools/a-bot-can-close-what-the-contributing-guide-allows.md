---
title: Before you open a pull request in someone else's project, read its workflows too, because a bot can close what the contributing guide allows
tags: [github, open-source, pull-requests]
added: 2026-12-31
updated: 2027-01-02
sources:
  - https://github.com/pydantic/pydantic-ai/blob/main/.github/scripts/pr_guard.sh
  - https://pydantic.dev/docs/ai/project/contributing/
  - https://github.com/mrdoob/three.js/blob/dev/.github/workflows/bot.yml
  - https://github.com/MatteoGabriele/agentscan-action
  - https://github.com/mrdoob/three.js/pulls?q=is%3Apr+label%3A%22Bot%3A+Likely%22
---

## Fact

Projects enforce their contribution rules with workflows, and these can be
stricter than the guide. Pydantic AI's guide invites "obvious one-line fixes"
without an issue. Its PR Guard still closes every outside pull request that
changes code, within about ten minutes, unless it links an open issue that is
assigned to the author, or that the author filed and a maintainer has answered.
Drafts and changes to documentation only are exempt.

Others judge the author instead of the change. three.js runs AgentScan on every
new outside pull request: it reads the account's recent public activity, and the
workflow closes the pull request when that looks automated, however good the fix.

Getting past the bot is not being let in. three.js's guide welcomes "the
thoughtful use of AI tools", yet maintainers also put the label on by hand, and
the workflow then closes the pull request with a fixed text. Of 54 with that
label in early January 2027, 16 had it from a person. One of those was reopened
within hours and merged within a day: its author had replied that an AI found the
bug and wrote the fix, that they had read it, and in one sentence what was wrong.

## Why it matters

A fix that is written and tested is closed before anyone reads it, and stays
visible as a closed pull request under the author's name.

## How to apply

- Before you write the fix, search `.github/` for `pr close`, `closed`, `guard`
  and `agentscan`, and read the bot comments on a few outside pull requests that
  were closed lately.
- When an issue has to come first, file it with a small reproduction and a link
  to the branch with the finished fix. Open the pull request after a maintainer
  has responded, with `Closes #N` in its text.
- When an AI wrote the fix, expect that to be judged and not only the code. Say
  so in the description, and have the person review the change before it is
  opened. If it is closed all the same, one short and honest reply is worth it.
