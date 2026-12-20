---
title: Node.js does not accept pull requests opened by automated tooling, and asks contributors to disclose AI use
tags: [node, open-source, github, agents, dco]
added: 2026-12-21
sources:
  - https://github.com/nodejs/node/blob/main/doc/contributing/ai-guidelines.md
  - https://github.com/nodejs/node/blob/main/doc/contributing/pull-requests.md#commit-message-guidelines
  - https://ai-coding-assistants-policy.openjsf.org/
---

## Fact

The nodejs/node AI policy follows the OpenJS Foundation's policy:

- Pull requests must not be opened by automated tooling unless the project
  approved it in advance.
- A contributor who used AI should say so, and say how they verified the
  output. Name a for-profit tool in the PR description, not in the commit
  message.
- Messages written entirely by AI must not be pasted into PRs or issues.
- Replies in review must be the contributor's own.
- AI code the contributor has not understood and tested gets closed.
  Repeated or dishonest use can get them blocked.

Every commit also needs the human author's `Signed-off-by` (DCO) line.

## Why it matters

An agent told to "file a PR (or issue) on Node" breaks these rules if it does
it itself, on the person's account, in its own words and without disclosure. A
person's rule against crediting their AI assistant then conflicts with the
disclosure the project asks for.

## How to apply

- The agent may find the cause, write and test the patch, and push a branch to
  the person's fork. The person opens the PR and writes its text and the
  replies.
- Agree on the sign-off and the disclosure first. Wording without a brand
  ("a coding agent") is what the guide suggests.
- Read a project's CONTRIBUTING for an AI policy before an agent opens anything
  there.
