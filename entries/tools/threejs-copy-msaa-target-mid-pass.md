---
title: What lies behind water can be copied out of a multisampled target in the middle of a three.js render, from a dummy mesh's onBeforeRender
tags: [three.js, webgl, water, refraction]
added: 2026-12-25
---

## Fact

Transparent objects are drawn after all opaque ones, sorted by `renderOrder`. An
empty transparent mesh with a low `renderOrder` therefore has its
`onBeforeRender` called at the exact moment when the opaque picture is complete.
A `blitFramebuffer` there resolves the multisampled colour and depth into
textures, and the water drawn next can read both.

## Why it matters

Refraction, depth fog and shore foam need the scene behind the surface. The
usual way is a second render of the whole scene without the water, which costs
as much as the frame. The copy costs one resolve.

## How to apply

```js
const { __webglMultisampledFramebuffer: from } = renderer.properties.get(target);
gl.bindFramebuffer(gl.READ_FRAMEBUFFER, from);
gl.bindFramebuffer(gl.DRAW_FRAMEBUFFER, renderer.properties.get(copy).__webglFramebuffer);
gl.blitFramebuffer(0, 0, w, h, 0, 0, w, h, gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT, gl.NEAREST);
gl.bindFramebuffer(gl.FRAMEBUFFER, from); // what three.js believes is bound
```

- A multisampled blit cannot scale, and wants the same colour and depth formats
  on both sides, so give the copy a matching `type` and `DepthTexture`.
- Set the mesh's `frustumCulled = false`, or it is skipped and the copy is old.
- A blit obeys the scissor test, so switch that off around it.
- With no multisampling the source is `__webglFramebuffer` instead.
- The two property names are internals: check them after a three.js upgrade.
