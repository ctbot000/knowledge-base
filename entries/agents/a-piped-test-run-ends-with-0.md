---
title: A coding agent pipes its test runs into tail, so the exit code says they passed; read what the tests wrote, too
tags: [agents, agent-design, testing, shell]
added: 2026-12-29
sources:
  - https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
---

## Fact

Models run tests as `npm test 2>&1 | tail -20`, to keep the output short. A
pipeline ends with the status of its last program, so that command ends with 0
whether the tests pass or fail. Of ten commands with a failed test in one
harness's recorded runs, eight ended with 0.

## Why it matters

Whatever goes by the exit code takes such a run for green: the harness shows a
success, and a rule like "do not finish while tests fail" never applies.

## How to apply

- Take a run for failed when the tests' own status is not 0, or when the output
  says so: a line that sums up (`ℹ fail 1`, `1 failed | 3 passed`), or an error
  at its end. The last such sign decides. It counts more than a 0, since some
  hand-written test files count their failures and still end with 0.
- `set -o pipefail` for every command is no way out. It makes `| head` end with
  141 once it has enough, and `| grep` with 1 where nothing matches.
- When in doubt, count the run as passed, and try the rule on recorded work
  before relying on it. Failures also come from new tests run against the old
  code on purpose, from copies in other folders, and from commands that only
  have "test" in their words. Until those were left out, one turn in eight
  ended with a warning; afterwards one in 26 did, most of them rightly.
