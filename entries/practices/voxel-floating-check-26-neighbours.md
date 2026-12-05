---
title: A voxel build's floating-part check must flood over all 26 neighbours, before inner blocks are hidden
tags: [voxel, graph-search, procedural-generation]
added: 2026-12-05
---

## Fact

Finding the parts of a block structure that touch nothing standing on the
ground is a flood fill from the ground layer. It reports joined parts as
floating in two common cases:

- **Six neighbours only.** A rasterised slanting line or slope steps
  diagonally, so its cells touch only at edges or corners. Flooded through
  faces alone, every cell after the first is "floating", even though it
  looks joined.
- **After culling.** Dropping the inner blocks nobody can see removes the
  cells that join one part to another through their insides.

## Why it matters

Each false report triggers a fix: in an LLM design loop, another round trip
of a minute. It can also add supports nobody needs. A slanted tail, a
diagonal beam or a staircase shows up as an error on every design.

## How to apply

- Flood from every cell at y = 0 through all 26 offsets: faces, edges and
  corners.
- Run the check on the full cell set, then cull the inner blocks.
- In tests, include a corner-touching diagonal line made of a real block.
  Check that its cells exist, so the test cannot pass on an empty part.
