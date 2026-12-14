---
title: A three.js ExtrudeGeometry's flat faces have vertices only on the outline, so colour painted per vertex cannot vary across them
tags: [three.js, graphics, geometry, vertex-colors]
added: 2026-12-14
sources:
  - https://threejs.org/docs/#api/en/geometries/ExtrudeGeometry
  - https://github.com/mrdoob/three.js/blob/dev/src/geometries/ExtrudeGeometry.js
---

## Fact

`ExtrudeGeometry` (and `ShapeGeometry`) triangulate a shape's caps from its
outline points alone: no vertex lies inside the outline. Checked on r186: a
32-point circle extruded gave 90 front-cap vertices, every one on the rim,
none inside. `CircleGeometry` adds just its centre; `RingGeometry` with
`phiSegments` above 1 has rings of vertices all the way in.

## Why it matters

Vertex colours are interpolated linearly across each triangle, between its
three corners. With all corners on the rim, a colour computed per vertex from
its position (a sunburst, a radial glow, a label in the middle) only ever
samples the edge: the face comes out a flat blend of rim colours, with long
thin triangles smearing them across the middle. Nothing errors, and the sides
of the extrusion, which do have vertices along their length, look right, so it
reads like a bug in the paint function.

## How to apply

- To vary colour across a flat face, layer a geometry that has interior
  vertices just over it: a `RingGeometry(tiny, 1, theta, phi)` scaled to the
  face (radial gradients), a subdivided `PlaneGeometry` clipped by a texture,
  or a `ShapeGeometry` of an inner outline for a hard-edged region.
- Or use a texture or a shader on the cap group (`geometry.groups[0]` is the
  caps, `[1]` the sides) instead of vertex colours.
- To check a geometry, count vertices whose distance from the centre is
  clearly less than the outline's: zero means per-vertex paint cannot show a
  gradient there.
