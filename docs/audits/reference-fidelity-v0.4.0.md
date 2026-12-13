# Reference fidelity optical audit — v0.4.0

## Evidence and implementation

Compared live original JCM, Archisvaze SVG, Kube and prior Recommended source at d41cc16c2296d719324b238010f33b2911a4cb03. Review #2 remains open; this release is a substantial optical recovery milestone, not completion of all reference fidelity work.

### Original code and source checks
- JCM revision 344ff65d2302b4282f1981aadd78e494a59bee92: original displacementMap and createFilter extracted, original 48-entry LRU, 11 filter primitives, 3 RGB channel displacements, channel recombination and saturation. Hero preset 180x180 radius90 bezel46 strength69 blur2 chroma.5 sat1.8 tint.02. Original 140ms resize strategy not fully ported. 
- Archisvaze revision dd9e4acdbd614fa4335e51da0540f3b5e5811296: original SURFACE_FNS, calculateRefractionProfile (128 samples), generateDisplacementMap and generateSpecularMap; 9-stage filter reconstructed from source. Preset 300x200 radius60 thickness80 bezel60 IOR3 scale1 blur.3 specular opacity.5 saturation4. Corrected angle default rounding after first comparison. Both MIT notices are included in standalone HTML and third-party directory.
- Kube: observed live filter geometry and parameter values; independently generated maps from MIT physical-profile code, not copied Kube bundle/assets. Switch 146x92 scale22.26064761799501 blur.2 sat6 spec.5; Slider 90x60 scale33.55247536661358 blur0 sat7 spec.4. Magnifier 210x150, separate center magnification scale24 and edge scale98.24713343067756, sat9 spec.5. Exact same filter stages and measured scalar parameters do NOT establish map equivalence or animation parity. Dark palette adapted; original bright palette toggle. Explicit exact-component optics toggle defaults to Kube reconstruction; user may select global renderer instead. Searchbox now scale(.8) to 1 with 420x56 geometry, timing still independent approximation.
- Recommended: extracted original catalogLensDistance, catalogGlassPoint, catalogOpticalPath from d41cc16c. Uses original ordered coordinate transform in guide vector scene and SVG field adapter. New layer-stage canvas uses actual surface rectangles, parent-first projection, selected nested layer, 1.05/1.8 blur tiers, contact-driven waves. This is not a full port of original ambient mesh, sharp/exclusive masks or console fracture runtime. Original iOS close artwork, paths, scatter, frame capture/freeze/release and strike/heal CSS reused in shared controller (4 instances), with 340ms burst close. Original contact point / elastic press code extracted and adapted; mesh contact propagation on layer scene, not global original mesh.
- Per-renderer presets and independent stored values, parameters visible by engine, identical-shape lock, live backdrop comparison, direct original links. Archisvaze WebGL original link only: no arbitrary DOM shader support claimed.

### Browser MCP source/candidate comparison at High
FNV-1a fingerprints of generated PNG data URL in same Chromium browser (not cryptographic proof or full visual screenshot parity):

| Test | Original | Candidate |
|---|---|---|
| JCM hero displacement PNG | a9dcd068 | a9dcd068 |
| JCM RGB scales | 69.00 / 66.58 / 64.17 | 69.00 / 66.58 / 64.17 |
| Archisvaze displacement PNG | 9ad3593a | 9ad3593a |
| Archisvaze specular PNG | 7f889c9f | 7f889c9f |
| Archisvaze scale | 238.0499630939236 | 238.0499630939236 |

Confirmed named filter stages JCM 11, Arch 9, Kube magnifier 11 and blur no displacement; screenshot visual check of each on text. Geometry lock maintained 300x200 when switching arch to JCM. In preceding candidate all 19 slides passed single visible screen/no desktop viewport overflow and no JS error; final candidate focused tests passed identical source fingerprints, mode switch, reference control, slider fill at 0/1/10/37/50/99/100%, switch state, search focus, staged contents/notes/demo window closing, layer actual 5 surfaces. One combined final test timed out at MCP CDP boundary; shorter checks succeeded. Full performance characterization not established. No claim of full pixel parity, native touch, cross-browser or exact Kube maps. No changes to original repositories.

### Remaining #2 work
F01: JCM and Arch original optical map/filter algorithms recovered; Kube maps independently approximated, no license confirmed.
F02: separate modes and explicit override done; WebGL linked only.
F03: original coordinate transform + live layer demo; full original scene, exclusive masks and arbitrary DOM parity pending.
F04: measured Kube optical parameters/geometry done; exact maps/drag dynamics and pixel parity pending.
F05: scale expansion restored as measured; exact transition curve and iOS search fidelity pending.
F06: original shared close controller integrated; all interruption states and visual parity not comprehensively tested.
F07: original contact rebound and light layer, limited scene propagation; remaining global mesh and state coverage.
F08: complete empty-glass fracture lifecycle still pending.
F09: complete cinematic hero/semantic/platform/card runtime still pending.
F10: expanded live optical controls, separate presets; some source-specific parameters and WebGL not integrated.
F11: High uses full-resolution original maps, Balanced downscales, Low fallback; worker offload, resize debounce, benchmark budgets and real mobile tests remain.

Keep issue #2 open and #1 user acceptance open. User explicitly requested a new review release before commenting.