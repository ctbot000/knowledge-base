---
title: A first xcrun simctl call can run Xcode's first-launch install of system packages
tags: [macos, xcode, simctl, agents]
added: 2026-11-29
---

## Fact

On a Mac where Xcode is installed but its first-launch tasks have never run,
`xcrun simctl` — even `simctl list runtimes` — runs them before it answers. It
prints `Install Started`, a percentage bar and `Install Succeeded`, and the
system installer puts Xcode's CoreTypes, MobileDevice and XcodeSystemResources
packages into `/Library` and runs their postinstall script. Seen with Xcode
27.2: about 26 seconds, with no password prompt.

## Why it matters

A command that reads like a harmless probe changes the system: it is the
install Xcode asks permission for when it is first opened. An agent checking
whether a simulator exists makes that change unasked, and the call takes half
a minute instead of a moment.

## How to apply

Probe with `xcode-select -p` and `xcodebuild -checkFirstLaunchStatus`, which
only checks (exit status 0 once nothing is pending). When first-launch tasks
are pending, ask before running `simctl`, or run `xcodebuild -runFirstLaunch`
on purpose. `/var/log/install.log` records what an install put in.
