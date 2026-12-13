# Product discovery

Status: interactive design guide review v0.3.0; visual reference recovery completed for review; component-by-component discovery and final approvals pending.

## User-stated goals

- Centralize and maintain existing Liquid Glass work for reuse across projects.
- Publish an interactive site from `master` via GitHub Pages with automatic deployment.
- Provide an individually reviewable catalog of interactive elements, with separate tabs for approved and unapproved elements during development.
- Provide several clickable application-screen prototypes; select source applications and screens during discovery.

## Discovery workflow

Use `grill-with-docs`, `grilling` and `domain-modeling`. Work in rounds of 2–3 related, currently unblocked questions, with a recommended answer for each. Research facts independently; record settled decisions as they are made and do not reopen them without new evidence or user request. Keep tentative ideas separate from decisions. After shared understanding is confirmed, use `to-spec`, then `to-tickets` for approved work.

## Reference collection

- [001 — JCM Liquid Glass Components](references/001-jcm-liquid-glass-components.md): selected optical refraction and live material tuning reference only. Component designs remain unapproved; dock/sidebar disliked, toolbar needs separate review.

- [002 — Prabin Pebam catalog coverage](references/002-prabinpebam-catalog-coverage.md): comprehensive catalog and individual previews only; candidate inventory for review. Explicitly reject source styling, optics and component behavior.

- [003 — Archisvaze optical glass](references/003-archisvaze-optical-glass.md): selected alternate optical model and extended parameter lab, SVG and WebGL to compare.

- [004 — Kube](references/004-kube-liquid-glass.md): magnifier, switch and especially slider are strong references; search expansion partially selected, music player rejected; joint review of all visual demos pending.

- [005 — My Apps Recommendation / Recommended Tabs](references/005-my-apps-recommendation.md): primary internal reference for semantic icons, ordered optics, environmental reactions and fracture/healing.

## Agreed sequence

1. Interactive fullscreen HTML guide with live examples, global renderer/material/motion controls and slide-specific review. Review and iterate before production implementation.
2. Separate exhaustive component catalog: individual demos, approved and unapproved views, precise state/variant acceptance.
3. Separate clickable application prototypes, selected later.

Material (glass or solid) is independent from motion intensity (living or calm). Calm retains feedback. Review neighboring layer response, icon lifecycle, windows and source-specific controls. Record reference decisions neutrally. See [review issue #1](https://github.com/lgg/liquid-glass-design-pack/issues/1).

## Design manifesto and review 0.2.1

[Design manifesto](design-manifesto.md) captures cross-platform intent, independent material/motion, event-driven living UI, subtle confirmed heartbeat, performance profiles, complete scenario coverage and portable integration. User requested a one-shot review version before further grilling; all implementation details and component acceptance remain open. The guide adds platform mockups, simulated app-event states, adaptive quality and scenario demonstrations.

## Open topics

- Incoming reference materials and existing implementation inventory.
- Material behavior, component taxonomy, states and visual approval criteria.
- Catalog, prototype and review workflows.
- Technology, distribution, browser compatibility, performance and deployment details.

No framework, visual implementation, component approval, license for project code, or prototype selection has been decided. GitHub Pages is a stated goal, not an already deployed site.

## Visual recovery v0.3.0

User rejected v0.2.1 visual quality. Approved Recommended Apps main screen/iOS collection are the primary visual source; Kube Switch and Slider are explicit high-priority geometry and interaction targets. See [visual audit](audits/visual-recovery-v0.3.0.md) for all 19 screens, corrections and test boundaries. No new component acceptance assumed.

## Optical recovery v0.4.0

[Browser/source audit](audits/reference-fidelity-v0.4.0.md) records exact original JCM and Archisvaze SVG map recovery, measured independent Kube reconstruction, original Recommended close/contact code and remaining gaps. Issue #2 remains open; #1 stays user acceptance.

## Visual regression v0.5.0

User feedback and remediation tracked in [#3](https://github.com/lgg/liquid-glass-design-pack/issues/3). [Audit](audits/visual-regression-v0.5.0.md). Stable backgrounds, frameless icon art and close controls, exact reference-first behavior, and no layout shifts are explicit acceptance gates. Keep #1 and #2 open.

## Screen-by-screen review: 01

[Screen 01 changes and verification](audits/screen-01-v0.6.0.md). Global page canvas must be pure #000000 / #FFFFFF, no unsolicited ambient light. Review screen 01 before redesigning subsequent screens.
