# Reference 004 — Kube: Liquid Glass in the Browser

- [Article and live demos](https://kube.io/blog/liquid-glass-css-svg/)
- Published 2025-09-04.
- Review status: user-selected references for individual effects/behaviors; final component designs not approved.
- Source: article and embedded demo descriptions; no agent live pointer test or source-code import.

## User feedback: component-by-component

| Demo | Reference decision | What to retain / discuss |
| --- | --- | --- |
| Magnifying Glass | Strong positive | Magnification and edge refraction; study two displacement maps (bezel and zoom), movement, shadow and scaling; compare with JCM and Archisvaze. |
| Searchbox | Mixed / detailed review required | User likes the expansion animation. Other aspects are disliked but not specified yet. Review focus/blur, expansion/collapse, geometry, optics, text, clear action, timing and interruption individually; do not approve whole component. |
| Switch | Strong positive | Press/activation animation and responsive behavior; study lip profile that gives a zoomed-out center and refractive edges. Review press/hold/drag/release, on/off and keyboard/touch states. |
| Slider | Highest priority reference for slider | User considers this the best slider seen so far; preserve correct visual fill near the thumb while moving it, readability of actual value through thumb, and coherent track/thumb geometry and motion. Test min/max, short moves, continuous dragging, reversals, click-to-seek, release and interruption; no false fill gaps or lag. |
| Music Player | Explicitly rejected | Do not use its visual style, layout, animation or player implementation as a reference. Media player as a catalog category is not excluded; find better references separately. |

## Other visually demonstrable blocks — review individually with user

- SVG Displacement Map / Playground: surface choice, bezel, thickness, scale, live rendered preview; technical debug maps and charts are useful study material, not required catalog demos.
- Specular Highlight: adjustable direction of edge light; review appearance and motion, not theory.
- Combining Refraction and Specular Highlight: optical compositing approach to compare in Glass Lab, not a standalone UI component.

Exclude explanatory physics/math diagrams (Snell law, surface simulations, vector normalization, channel encoding) from the product demo inventory unless specifically requested. Keep their technical insight available for research.

## Technical findings and comparison

- Four surface profile families (convex circle, convex squircle, concave, lip); physics-inspired sampled displacement and specular maps combined in SVG. This is closer to Archisvaze's surface-profile calculation than JCM's quadratic edge falloff. Similarity does not establish common code or provenance.
- Magnifying glass combines bezel refraction and magnification; switch uses a lip profile and slider a convex profile. These are separate optical behaviors worth testing, not necessarily separate rendering engines.
- Author notes that live UI SVG backdrop filtering requires Chromium and changing shape/size can trigger expensive map rebuilds. Treat production readiness, compatibility, interpolation, caching and multilayer interaction as open technical issues.
- Article describes the work as experimental and mentions possible future open-source release. Do not assume a reusable code license; verify rights before any source reuse.

## Joint review agenda

Revisit the page together, section by section, with direct demo links/anchors where available. Prioritize Slider, Switch, Magnifying Glass and the liked part of Searchbox; identify exact approved and rejected behavior with concrete states. Agree optical playground features separately. Do not import player or blindly copy the full page. User approval applies to individual reference qualities, not the finished implementation.
