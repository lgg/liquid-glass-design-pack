# Visual regression review — v0.5.0

## Scope and user rules
Issue #3 captures every reported v0.4.0 issue. Primary visual reference: Recommended Apps approved home and iOS Explore, inspected current source 2dc4814d6b52e70ed117d0f9a3333e8a86bb6196 and live site. Kube Switch and Slider observed live. No new visual approvals assumed; original reference repositories untouched. #2 optical fidelity remains separate.

## Defects and corrections
| Area | Finding | Correction |
|---|---|---|
| Header | Theme button misaligned, 40px controls different baselines, malformed icon | Fixed grid, equal 44px controls and baseline, compact renderer labels, symmetric sun/moon artwork |
| Background | Unrequested central radial illumination on body/stages | Uniform backgrounds, no idle pseudo-element glow; explicit optical lab test backgrounds and event/contact highlights only |
| Contents | Outer horizontal overflow: width 678, scrollWidth 726; generic modal, close inherited chip border and shadow | Source iOS dialog material, header identity and single-column list; independent vertical scroll; no horizontal overflow at desktop, SVG clipped within layout |
| Notes | Oversized/overflowing generic form; native outline | Same modal design, fit-content, source-inspired input and keyboard focus; local dropdown positions inside dialog |
| All close controls | Generic hover/focus border/background, circular orbit | No chip class, no border/background/shadow, no permanent outline, remove orbit; retain original cross, two-strike, pressure, heal, burst; preserve visible focus on glyph |
| Copy/JSON | Missing original CSS for lit/trace/particles and staged editor | Latest source SVG and CSS, original stage transitions, no extra button frame; preserve Download sequence |
| Switch | Conflicting old active/checked transforms and generic glass styling | Dedicated thumb CSS, no frame or shadow beyond reference, explicit center 51.05/108.95, .65/.9 scales, active optical filter, original palette toggle |
| Slider | Generic focus outline and active border | Separate visual and interaction layers; zero border/outline, keyboard focus indicated by glyph glow, preserve fill-to-center and original measured filter |
| Events | Extra icon frames and circular wrappers | Remove decorative containers/extra SVG outline; maintain semantic paths and event response |
| Heartbeat | Lost/stale collapsed into unknown | Distinct real demo states, semantically tinted selected buttons, no idle warning blink |
| Feedback | Menu/conditional retry controls participated in layout | Anchor menu relative to trigger; retry/dismiss inside absolute toast; no layout shift |
| Review | Old copy text and absent export acknowledgement | Shortened review text, export acknowledgement, clipboard fallback, shared contact styling for actions |
| Windows | Reused modal CSS unintentionally stretched demo window during candidate audit | Separate real dialog and demonstration surface dimensions; 305px demo height at 1680x1031 |

## All-screen pass
Reviewed screenshots of all 19 candidate screens, opened original Recommended iOS modal and Kube switch, audited published v0.4.0 reported controls and computed style. Intro/material/optics/layers/motion/icons/fracture/windows/switch/slider/search/platforms/events/presence/performance/transfer/feedback/adoption/review all included. Final candidate fixes the window-height regression observed in that pass. Source typography, action/contact CSS, header and stable background applied globally. No claim that every scene has achieved final aesthetic approval.

## Browser verification
- Desktop Chromium 1680x1031: all 19 slides single visible and zero page horizontal overflow (candidate before final narrow-viewport polish). No observed JS errors in targeted checks. 
- TOC desktop client/scroll width both 718px; list 668px, no horizontal scroll. Modal cross computed border 0, background transparent, shadow none. Notes fit-content and dropdown contained in dialog. 
- Real mouse drags both directions of Switch: off center 51.046875, on 108.9375. CDP real 650ms press held active center 51.046875, y33.5, width131.3999, actual SVG URL; released checked true center108.9375, idle width94.8999. Slider real drag to 80%, output 80%, computed thumb border zero and container outline none.
- Menu open/cancel/error toast unchanged button positions: [123,18], [201,18], [295,18], [198,70]. 
- Mobile emulation 390x844: all 19 had zero page horizontal overflow. TOC inner list matched width, outer fracture overflow 5px corrected by narrowing clip. Full mobile sequence hit MCP timeout; repeated short DOM pass succeeded. Real touch/device acceptance remains open.
- Optical fingerprints on last candidate at High: JCM a9dcd068, scales 69.00/66.58/64.17; Archisvaze 9ad3593a/7f889c9f scale238.0499630939236. Same as v0.4.0 source comparison. No optical map regression detected.
- Copy/JSON idle computed states correct (lit hidden, JSON idle opacity1/editor0); combined timed real hover sequence exceeded Browser MCP timeout, so complete animation timeline not verified. No claim of exact visual/temporal parity.
- No separate intermediate remote CI. Publication workflow and Pages only after tested candidate.

## Remaining
#2 remains open for Kube map/animation parity, full Recommended scene/mesh/hero integration and performance. #3 remains open for user visual review and unverified animation/touch states. The stable background and no decorative icon-border rules must not regress. Full all-control exhaustive acceptance and mobile testing not claimed.