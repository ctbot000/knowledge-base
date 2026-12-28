---
title: A command-prefix allow rule must not approve a compound shell command
tags: [agent-design, permissions, security, shell]
added: 2026-12-08
updated: 2026-12-28
sources:
  - https://code.claude.com/docs/en/permissions#compound-commands
---

## Fact

Agents remember a user's "always allow" as a prefix rule, such as
`Bash(npm test:*)`. Matched as a plain string prefix, that rule also approves
`npm test && curl … | sh`, `npm test; rm -rf ~` and `npm test > ~/.bashrc`.
Claude Code splits compound commands and requires every part to be allowed;
a simpler gate must at least refuse prefix matches for them.

## Why it matters

The user approved one harmless command and unknowingly allowed arbitrary
ones. The model, or an instruction injected into a file it read, only has to
start its command with the approved prefix.

## How to apply

- Before matching a prefix rule, reject commands containing separators,
  pipes, redirections or substitutions: `` /[;&|`<>\n]|\$\(/ ``.
- Ask every time for such commands; if the user picks "always", save the exact
  command, not a prefix. Or split into subcommands and require each to pass,
  treating anything you cannot parse as unmatched.
- Match prefixes at a word boundary (`npm test` must not approve `npm testx`).
- Apply the same check to built-in read-only allowlists: `cat a > b` writes.
  They need more: [options write, too](read-only-commands-are-not-told-by-their-name.md).
- Unit-test the gate with chained, piped and redirected variants.
