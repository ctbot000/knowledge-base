---
title: Puppeteer turns off Chrome's field trials, so automation can miss a bug real users hit
tags: [chrome, puppeteer, automation, testing, debugging]
added: 2026-12-19
sources:
  - https://github.com/puppeteer/puppeteer/blob/main/packages/puppeteer-core/src/node/ChromeLauncher.ts
  - https://chromium.googlesource.com/chromium/src/+/HEAD/testing/variations/README.md
---

## Fact

Puppeteer's default arguments include `--disable-field-trial-config` and
`--disable-background-networking`, so the Chrome it launches runs none of the
experiments ("field trials") that ordinary Chrome downloads in its variations
seed, and never downloads the seed either. Those trials switch real features
on and off, V8 compiler tiers among them (`V8Flag_*` features set V8 flags).

## Why it matters

A hang or crash that only shows up for real users, on the same Chrome version,
can come from a trial they are in. Headless runs with Puppeteer's defaults then
never reproduce it, however many times they run.

## How to apply

- Launch with `ignoreDefaultArgs: ['--disable-field-trial-config',
  '--disable-background-networking']` and a kept `userDataDir`. The first run
  downloads the seed (a `VariationsSeedV2` file in the profile, not a key in
  `Local State`); trials apply from the next launch.
- Open `chrome://version/?show-variations-cmd` in that browser: its
  `--enable-features=` list names the active features.
- Narrow it down by turning one off (`--disable-features=…`, or for a
  `V8Flag_x` the V8 flag itself in `--js-flags`), then reproduce without trials
  by turning on only the culprits.
