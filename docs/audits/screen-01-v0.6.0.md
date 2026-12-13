# Screen 01 review — v0.6.0

User screenshot and feedback: weak static hero, awkward version label, detached toolbar labels, weak intro text and CTA, graphite rather than black/white. Source Recommended Apps stylesheet inspected: .catalog-page background #000, primary/secondary material, rounded CTA, neutral typography. User's explicit palette rule overrides any other source background: page canvas black #000000 / white #FFFFFF.

## Changes
- Page and intro canvas exactly black/white, no ambient light. Grid and line pattern are a deliberate optical test backdrop, not ambient illumination.
- Version label simplified, four toolbar labels moved inside equal-height controls, theme action has no extra frame.
- Intro copy rewritten, hierarchy and CTA changed, supported platforms listed. Original hero art retained only as a workspace icon, not the main illustration.
- Interactive workspace demonstrates a simulated worker with progress/completion, notification toggle, preview visibility, movable optical lens with keyboard controls, transparency adjustment and real clipboard action (failure is reported). Global material, motion, renderer and quality are connected to the existing renderer system. Automatic demonstration runs once in living mode if visible and not low/reduced-motion; replay and stop are explicit. Animation tied to simulation state; no idle decorative glow. Remaining screens not conceptually redesigned.
- No changes to existing optical algorithms. Other screens retain their previous demonstration surface styles; global page canvas rule applies everywhere. Mini switch/range are illustrative controls, not a claim of exact Kube parity.

## Browser verification
Chromium desktop 1680×1031, data-URL candidate: 19 slides, no detected JS errors, intro horizontal overflow 0, dark computed rgb(0,0,0), light rgb(255,255,255), light scene text rgb(34,36,42). One-shot simulation reached 100%; switch toggled false, preview hid/reopened lens, arrow moved lens, calm/solid class changes and navigation to material verified. Candidate screenshots inspected; light text contrast corrected after first screenshot. No complete mobile or all-screen visual acceptance. User requested sequential screen review; screen 01 remains pending approval. Issues #1–3 remain open.