---
title: GitHub reports a licence as "Other" once a paragraph of your own is added to its text
tags: [github, licensing, open-source]
added: 2026-12-23
sources:
  - https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository
  - https://github.com/licensee/licensee
---

## Fact

GitHub recognises a licence by comparing the whole `LICENSE` file with the
known texts. One extra paragraph in a short licence is enough to fail the
match: an MIT file ending in two lines about the data's separate terms was
reported as `other`, and as `mit` seconds after they were removed.

## Why it matters

The repository's sidebar, licence search, the API and tools that audit
dependencies then show an unknown licence, which many companies treat as "do
not use".

## How to apply

- Keep `LICENSE` to the exact text plus the copyright line. Put terms for data,
  fonts or images in a file of their own and link it from the README.
- Check after pushing:
  `gh repo view OWNER/REPO --json licenseInfo -q .licenseInfo.key`
