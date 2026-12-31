---
title: Mark an approval as used before the approved action runs, or a crash makes the agent do it twice
tags: [agent-design, permissions, reliability]
added: 2026-12-31
sources:
  - https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/
---

## Fact

An agent that waits for approval saves its conversation, and goes on from there
once a person has said yes. If it dies during the action, the next start finds
the same conversation and the same yes, and acts again: a second refund, mail or
comment. Writing "used" to the database before the call makes one yes worth one
attempt.

## Why it matters

The person approved one action. Nothing in the saved conversation shows that it
already ran, and the service rarely refuses the repeat.

## How to apply

- Read the decision and mark it as used in one transaction, then call the tool.
- On a start that finds a used approval, tell the model that the action may have
  happened, that it should check, and that a new attempt needs a new approval.
- Answers to questions can be used again, since they change nothing.
- Test it with an action that kills the process halfway, and count the effects.
