---
title: Alpha-to-coverage also writes the cut-out's alpha to the framebuffer, so the page shows through every leaf edge
tags: [graphics, webgl, transparency, foliage]
added: 2026-12-25
---

## Fact

`SAMPLE_ALPHA_TO_COVERAGE` uses the shader's alpha to pick which samples to
write. It does not reset it: the samples it writes carry that alpha. With
blending off, a leaf edge with alpha 0.4 leaves 0.4 in the canvas, over ground
that was solid.

## Why it matters

A browser composites the canvas with the page behind it, so foliage gets pale
or dark fringes that no lighting change touches. An opaque canvas
(`alpha: false`) hides it, but not from passes that read the target's alpha.

## How to apply

Keep the colour as an overwrite and only ever raise the alpha:

```js
gl.enable(gl.BLEND);
gl.blendEquationSeparate(gl.FUNC_ADD, gl.MAX);
gl.blendFuncSeparate(gl.ONE, gl.ZERO, gl.ONE, gl.ONE);
```

In three.js that is `CustomBlending` with `blendSrc: OneFactor`,
`blendDst: ZeroFactor` and `blendEquationAlpha: MaxEquation`. Nothing needs
sorting, because the colour is still written whole.

Related: [[alpha-test-foliage-thins-with-distance]].
