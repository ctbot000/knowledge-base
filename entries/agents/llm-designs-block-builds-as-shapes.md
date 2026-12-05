---
title: Have an LLM design block builds as parts made of parametric shapes, for code to compile into blocks
tags: [llm, tool-calling, voxel, procedural-generation, agents]
added: 2026-12-05
updated: 2026-12-05
---

## Fact

To get a block or voxel structure ("a giant pink unicorn", "a race car") from
an LLM, have it call a tool with a blueprint: named parts, each a few
parametric shapes. Shapes such as box, ball, dome, cylinder, cone, roof and
line, optionally hollow, use named blocks, and "air" carves out openings.
Code then compiles the blueprint into blocks.

GLM-5.4 designs builds that are easy to recognise this way, in about a
minute: a race car with wheels and a driver, a T. rex, a castle, an
884-block unicorn. A 4B local model (gemma3:4b) got the same guide and
schema and drew "a red race car" as one red slab. Below frontier size, the
shape format does not help.

## Why it matters

Listing blocks one by one costs output tokens for every block: thousands for
a medium build. A list like that cannot be checked or corrected by part.
Shapes stay small enough to think about. A compiler can also check them for
size, unknown blocks and parts floating in the air.

## How to apply

- Put the shape vocabulary, the block names, the sizes and one worked
  example in the system prompt. Take the blueprint through one tool call.
- Compile it, then check it. On a problem, send the problem back as that
  call's tool result once, and keep the better of the two tries.
- Make the checks agree with the guide. If the guide lets stars float but a
  check sends floating stars back, the model stands each star on a pole.
  Let small loose pieces be, and send back only big ones.
- Keep the part names and a line for each part. Building part by part with
  narration ("now the mane!") then comes for free.
- Allow designing only with a capable model. With a small fallback model,
  offer ready-made builds instead.
- To change a build, give the model its old blueprint and the change, then
  diff the compiled blocks. Compile at the old offset: re-centring on a new
  bounding box shifts every block and turns a one-letter fix into a rebuild.
