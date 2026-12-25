---
title: The transpose of a model matrix undoes its rotation but applies its scale a second time
tags: [shaders, matrices, ray-tracing, three.js]
added: 2026-12-25
---

## Fact

`transpose(mat3(modelMatrix)) * v` takes a world vector back into a model's own
space only while the model has no scale. With a uniform scale `s` it returns
`s²` times the right answer, because `M = sR` gives `MᵀM = s²I`. The normal
matrix goes the other way: it turns a direction correctly but leaves it `1/s`
long.

## Why it matters

Shaders that trace rays inside a mesh (refraction, gems, parallax rooms,
raymarched volumes) bring the eye into the model's space, usually with the
cheap transpose. At scale 1 everything is right, so the mistake waits for the
first time the model is shown small, in an icon, a hand or a shop window: the
eye lands almost at the model's middle, every pixel's ray leaves at a wrong
angle, and the light coming out, with normals `1/s` times too long, blows
out. It reads as an exposure problem, not a matrix one.

## How to apply

Divide by the squared scale, which is any column dotted with itself, and
normalise whatever the normal matrix returns:

```glsl
mat3 m = mat3(modelMatrix);
vec3 eye = transpose(m) * (cameraPosition - modelMatrix[3].xyz) / dot(m[0], m[0]);
vec3 seen = normalize(normalMatrix * direction);
```

For a scale that differs by axis there is no such shortcut: use
`inverse(m)`, worked out once per object rather than per vertex.

Look at a model at half and at a tenth of its size before trusting a shader
that traces inside it.
