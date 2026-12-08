---
title: npm 11 and later skip dependency install scripts that allowScripts has not approved, and still exit 0
tags: [npm, node, ci]
added: 2026-09-23
updated: 2026-12-08
sources:
  - https://docs.npmjs.com/cli/commands/npm-install-scripts
  - https://github.com/npm/cli/blob/latest/workspaces/arborist/lib/install-scripts.js
  - https://github.com/npm/cli/pull/10427
---

## Fact

Recent npm (seen in 11.19 and 12.2) does not run dependencies' `preinstall`, `install`
or `postinstall` scripts unless the package is approved in the `allowScripts`
field of `package.json`. Unapproved scripts are skipped, the install exits 0,
and the only sign is a warning at the very end of the output ("package has
install scripts not yet covered by allowScripts").

## Why it matters

Whatever a script was meant to fetch or build is missing: Puppeteer's browser
download, native addons compiled by node-gyp. The failure surfaces later, at
runtime, and often only on a fresh machine or CI runner, because a cache left by
an older npm hides it locally.

## How to apply

- Approve once and commit the result:
  `npm install-scripts approve <pkg> --no-allow-scripts-pin`.
- Approvals are pinned to the installed version by default (`pkg@1.2.3`), so the
  next upgrade silently drops back to skipping; `--no-allow-scripts-pin` writes
  a name-only entry.
- `--allow-scripts` on the command line is an error in a project install; it is
  meant for `npx` and global installs.
- In CI, run the tool's own download step explicitly (for Puppeteer,
  `npx puppeteer browsers install chrome`); it is a no-op when already present.
- `(install scripts present)` in place of a command means npm found no script
  in the installed package; look in `node_modules/<pkg>` before approving.
  fsevents 2.x is the common case (`node-gyp rebuild` on a first install, from
  registry metadata): a prebuilt binary, no install script, no `binding.gyp`,
  so it works blocked. Leave it, or `npm deny-scripts fsevents`.
