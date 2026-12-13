# Reference 001 — jcm-developer/liquid-glass-components

Status: selected visual reference for optical material and its live tuning only. No component or implementation is approved by this reference.

- [Interactive demo](https://jcm-developer.github.io/liquid-glass-components/)
- [Material playground](https://jcm-developer.github.io/liquid-glass-components/#playground)
- [Source repository](https://github.com/jcm-developer/liquid-glass-components)
- Inspected revision: `344ff65d2302b4282f1981aadd78e494a59bee92`. Upstream advertises MIT licensing; retain original license and copyright if code is reused.

## User feedback / selected qualities

- The draggable circular lens near the top of the page is an excellent optical reference.
- Preserve the convincing displacement of the actual backdrop, especially text and other high-contrast details around the curved edges. Avoid substituting a generic frosted blur.
- The ability to adjust the material interactively and see changes immediately is also a strong reference.
- Dock and sidebar designs are explicitly disliked; toolbar has substantial shortcomings. Most other components are not accepted as design references by default. Assess every component separately against other sources and our own work. The component inventory and its approval are still open.

## Technical observations (source inspection, not our architecture decision)

- [Refraction engine](https://github.com/jcm-developer/liquid-glass-components/blob/344ff65d2302b4282f1981aadd78e494a59bee92/skills/liquid-glass/snippets/liquid-glass.js#L100-L190): generates a geometry-dependent Canvas displacement texture. R/G channels encode horizontal/vertical offsets from a rounded-rectangle edge normal; displacement is concentrated in a curved bezel, with quadratic falloff and a largely undistorted center. SVG filter uses pre-blur, per-channel displacement and recombination for chromatic fringe, then saturation.
- [Application and resizing](https://github.com/jcm-developer/liquid-glass-components/blob/344ff65d2302b4282f1981aadd78e494a59bee92/skills/liquid-glass/snippets/liquid-glass.js#L287-L338): per-element SVG backdrop-filter; reuses cached geometry maps, temporarily scales the existing map during resizing and regenerates after settling.
- [Hero lens](https://github.com/jcm-developer/liquid-glass-components/blob/344ff65d2302b4282f1981aadd78e494a59bee92/site/index.html#L1330-L1391): draggable with pointer capture and arrow-key support, refraction on/off, adjustable strength, alternate wallpapers; lens strength is intentionally higher than surrounding controls.
- [Playground](https://github.com/jcm-developer/liquid-glass-components/blob/344ff65d2302b4282f1981aadd78e494a59bee92/site/index.html#L1500-L1565): live parameters and copyable CSS tokens. Upstream example defaults: refraction 48, bezel 22px, frost 2px, tint 0.08, rim 0.60, chromatic edge 0.50. These are comparison values, NOT our chosen defaults. Parameter updates are batched by animation frame.
- [Material tokens](https://github.com/jcm-developer/liquid-glass-components/blob/344ff65d2302b4282f1981aadd78e494a59bee92/skills/liquid-glass/snippets/tokens.css): separate optics, tint, rim and blur fallback.
- [Capability gate](https://github.com/jcm-developer/liquid-glass-components/blob/344ff65d2302b4282f1981aadd78e494a59bee92/skills/liquid-glass/snippets/liquid-glass.js#L61-L80): upstream enables the SVG path on Chromium, disables it by default for coarse-pointer devices and respects accessibility preferences. This is a limitation to evaluate, not an accepted restriction for our project.
- Upstream advises against layered glass. Do not adopt that restriction automatically; evaluate actual cross-glass interactions and compositing separately during discovery.

## Future comparison / acceptance candidates

Test lens motion over text, fine lines, icons, imagery and other glass surfaces; observe edge distortion, clarity at the center, material tuning, moving backgrounds, different sizes and performance. Compare with upcoming references and existing project work. Candidate for a dedicated optical material playground, separate from component review; final design and parameters remain to be agreed.

No upstream code or visual components have been imported. Source inspection only; no live pointer/visual acceptance test performed by the agent.
