---
title: Google's CLA check counts every Co-authored-by trailer as a contributor who must sign
tags: [github, open-source, cla, git, agents]
added: 2026-11-30
sources:
  - https://cla.developers.google.com/
  - https://opensource.google/documentation/reference/cla
---

## Fact

The `cla/google` check on Google-run GitHub projects lists the commit author
and each `Co-authored-by:` trailer of every commit as a separate contributor,
and passes only when all of them are covered by a CLA. A trailer naming an
address nobody can sign for — an AI assistant's or a bot's `noreply` address —
keeps the check failing after the human author has signed.

## Why it matters

Coding agents often add a co-author trailer to every commit by default. On a
pull request to Puppeteer, Chromium-adjacent tools, Go, Angular or any other
Google project, the PR then stays blocked with "Missing CLA from one or more
contributors", and signing the CLA yourself does not clear it.

## How to apply

- Before committing to a Google project, decide with the person whether the
  commits carry such a trailer; disclose the assistant in the PR description
  instead if they want it said.
- To clear the check, rewrite the branch without the trailer (amend or rebase,
  then force-push the PR branch) and use the check's "New Contributors" link.
- The human author signs at cla.developers.google.com with the email their
  commits use; the check names each contributor it could not match.
