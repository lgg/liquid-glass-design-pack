# Visual reference recovery — v0.3.0

## Scope and evidence before implementation

User rejected v0.2.1 visual quality. Primary reference: approved Recommended Apps main screen and iOS Explore collection (source fc14e11f4d3c365c7bdcf8cf21880eb1d6476f0d); Kube Switch and Slider are selected close-match visual/interaction targets. Browser MCP opened both sites and the guide, opened the original iOS collection and guide contents dialogs, captured each of the 19 old guide screens, inspected Kube idle and forced-active geometry. All previously recorded references and decisions remain available.

## Findings and correction plan

| Screen | Defect | Correction in 0.3.0 |
|---|---|---|
| Global chrome | Four native selects, tiny plain navigation, opaque modal, flat list, default form controls | Glass triggers and custom keyboard-operated option popovers, icon artwork, glass contents and notes, glass inputs and file picker |
| 01 intro | Generic rotated line icon, text collisions, blue stage | Actual Recommended logo art and reactive cells; neutral background; remove collision |
| 02 material | Unicode symbols, generic rectangles | Layered SVG artwork, neutral metal/solid distinction |
| 03 optics | Weak blur, native controls, lens little visual depth | Crisp optical test scene, custom parameter styling, stronger edge/specular contrast |
| 04 layers | Oversimplified card and thin grid | Metal segmented control, selected surface, clearer vector grid and contact response |
| 05 motion | Plain settings/download icons | Reuse actual Recommended collection-art and subscribe animation; distinguish calm/solid |
| 06 icons | Generic eye/copy/download | Reuse source eye, copy, subscribe and JSON art, namespace SVG IDs, preserve semantic state feedback |
| 07 fracture | Simplified cracks, generic close glyph | Actual close artwork, original six main/seven branch/seven impact paths, adapted two-strike timeline, held stress and healing |
| 08 windows | Empty stage, no real content | iOS collection-like glass window, visible entry/exit source, selectable sample rows |
| 09 switch | Round thumb, muted blue track, no drag or forced state | Kube: 160×67 track, 146×92 lens scaled .65 in idle, green on, active enlarged lip lens, pointer drag and force-active demo |
| 10 slider | Circular thumb, wrong track, no active optical capsule | Kube: 330×14 track, 90×60 capsule scaled .6 idle; active clear convex lens; actual fill to center, direct drag and force active |
| 11 search | Tiny default-looking field | iOS collection-inspired field, expanding capsule, semantic search/clear |
| 12 platform | Generic flat buttons | Reuse platform SVG marks, glass tabs and differentiated shells |
| 13 events | Unicode symbols and tiny cards | Semantic layered artwork, status indicators and event-specific visual states |
| 14 presence | Tiny generic glyph | Service tile, quiet light only on confirmed state |
| 15 performance | Flat card and controls | Glass metrics, clear quality-state treatment |
| 16 transfer | Native file button | Glass drop target and custom accessible chooser, state-specific feedback |
| 17 feedback | Tiny plain actions | Distinct glass action buttons, popover and toast treatments; hidden controls actually hidden |
| 18 adoption | Generic four boxes | Illustrated semantic cards with shared glass treatment |
| 19 review | Plain CTA stack | Glass review panel with custom icons, glass notes and export |

## Verification

Desktop Chromium through Browser MCP, 1680×1031. Opened all 19 redesigned screens, compared screenshots (some scaled by browser), modal contents, active Switch and Slider. DOM smoke passed for each screen: exactly one visible, no viewport overflow at tested size. Checked custom menu selection, quality switch, contents navigation, active optical filter, 0/37/100% slider geometry, window open/close, fracture strike/heal/reopen, search, platform selection, simulated worker, toast and retry, local file drop, note save and retained artwork. Subsequent targeted checks passed for hero click relay, hidden retry, preservation of action decoration across state updates. Actual MCP mouse drags: switch changed off to on, slider moved to 80% with matching output. No JS errors during smoke. No separate intermediate remote CI.

## Provenance and remaining acceptance

- Recommended source revision pinned above: reuse actual hero SVG, preview/subscribe/JSON/copy/collection artwork, platform marks, close artwork, fracture paths, selected CSS animations and cursor feedback. Adapted to guide rather than importing the full catalog runtime. Source project unchanged.
- Kube source reuse rights not confirmed: independently implement measured geometry and state transitions, compare live results, do not claim pixel-identical before acceptance. Default Recommended optical selection uses physical lip/convex profiles for these two components; other modes remain selectable.
- Full arbitrary DOM inter-layer optical compositing, precise reference renderer parity, source hero cinematic runtime parity, and advanced optical effects remain separate review work. Current guide still simulates app events. Other browsers, real touch/mobile, accessibility and performance budgets are not yet comprehensively verified. No final user approval implied.

References: [001–005](../references), [review issue #1](https://github.com/lgg/liquid-glass-design-pack/issues/1).