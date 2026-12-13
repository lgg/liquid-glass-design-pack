# Reference 003 — Archisvaze Liquid Glass

Status: selected optical quality and parameter playground reference; independent candidate alongside JCM. No production renderer or component approved yet.

- [SVG demo](https://liquidglass.archisvaze.com/)
- [WebGL demo](https://liquidglass.archisvaze.com/webgl.html)
- [Repository](https://github.com/archisvaze/liquid-glass)
- Source revision checked on 2026-12-13: dd9e4acdbd614fa4335e51da0540f3b5e5811296.

## User feedback

Excellent optical appearance and extensive live controls. Preserve as a distinct reference, compare with JCM, do not assume same implementation.

## Comparison

JCM generates a rounded-shape displacement map using a quadratic edge falloff and separate RGB displacement for chromatic fringe. Archisvaze SVG instead computes a sampled refraction profile using thickness, bezel, surface height functions and refractive index; separate displacement and specular maps are composited. Both use SVG backdrop-filter in Chromium. Archisvaze also has a Three.js shader demo that samples an image texture, not arbitrary live DOM content; assess general UI compositing separately. Its SVG code export is geometry-specific. No performance or visual parity claim has been tested.

Sources: [SVG implementation](https://github.com/archisvaze/liquid-glass/blob/dd9e4acdbd614fa4335e51da0540f3b5e5811296/index.html), [WebGL implementation](https://github.com/archisvaze/liquid-glass/blob/dd9e4acdbd614fa4335e51da0540f3b5e5811296/webgl.html).

## Material lab candidates

Shape presets (card, pill, button, circle), dimensions, radius, surface profile, thickness, bezel, IOR, displacement scale, blur, specular opacity/saturation, inner and outer shadows, tint and background selection. Consider saved parameters, shareable configuration and export, but agree these individually during discovery.

Test both optical models against identical text, images, moving content, overlapping glass, shapes and browser/device budgets. Do not select or merge renderer paths prematurely. MIT code license upstream; background photos excluded from that license. No code imported.
