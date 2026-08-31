# Sprint 8 — Faces & Theme Packs

**Status:** Not started
**PRD phase:** 6 ("Bring in ai-visualizer's face-plugin system; build the Jarvis theme pack, then a second")
**Requirements:** FR-SKIN-1, FR-SKIN-2, FR-SKIN-3, FR-GOV-5, FR-MON-1 (full Persona monitor)
**Prerequisites:** Sprint 5 exit criteria. Can start any time after; independent of Sprints 6/7.

## Goal

The presence layer: faces as ai-visualizer plugin folders on the shared signal bus, themes as cosmetic bundles, and the enforcement — by plugin boundary, not convention — that no theme can reach gate logic. Jarvis ships first; a second pack (Batcomputer, Ultron, or HAL — owner's pick) ships before the contract is declared general, per the PRD's own discipline.

## Tasks

### T8.1 — Face plugin host (FR-SKIN-1)
- Adapt ai-visualizer's plugin contract (MIT, per Sprint 0 audit): a face is a folder with `index.html` calling `AV.init()` and reading `AV.state` / `AV.env` / `AV.samples` off the 3-file signal bus.
- Bridge the Coordinator event stream into the signal bus's shape (mode, activity, speech amplitude for mouth/glow animation, alert states). The bridge is one-directional: bus consumers get derived presentation state, never raw gate internals and no write path back into the Coordinator.

### T8.2 — Persona monitor (FR-MON-1)
- Monitor A layout: active face full-bleed with the always-visible current-mode badge composited over it. This is the face's page, not the HUD — but served by the same stack so `/api/summon` can broadcast to it.

### T8.3 — Theme pack format (FR-SKIN-2)
- A theme pack bundles: face variant reference, color-token file, personality copy/voice lines (the strings Sprint 5 and Sprint 6 externalized), optional boot sound. Define the pack manifest (JSON schema alongside the mode schema), loader, and live switching (config and command).
- Build **Jarvis** completely. Then build the second pack from scratch against only the documented contract — every place the second pack needs a contract change is a contract bug; fix the contract, then declare it.

### T8.4 — Boundary enforcement (FR-SKIN-3, FR-GOV-5)
- Structural enforcement that theme/face plugins cannot touch gates: they load in a context with no import path / no API surface into Coordinator internals — only the read-only presentation bridge. Whatever the runtime is, make the boundary technical (separate process, sandboxed iframe, restricted API — record the mechanism in decisions.md).
- A theme may reword gate-card copy via the externalized strings; the digest's action content is composited outside theme control. Test: a hostile test theme that tries to (a) alter a digest render, (b) auto-approve, (c) suppress a card — all three must fail structurally, not by code review.
- Mode `personaOverrides.suggestedTheme` activates only as a suggestion; the operator's explicit theme choice always wins (schema already says so — implement it).

## Exit criteria

1. Jarvis pack live: face animates with speech/activity, mode badge always visible, boot sound plays, themed voice lines used by TTS.
2. Second pack built without contract changes (or with contract fixes documented and re-verified against Jarvis).
3. Live theme switch mid-session changes look/voice and provably changes nothing about gating (same test flow before/after switch, identical gate events).
4. Hostile-theme test suite passes: no digest tampering, no auto-approval, no card suppression possible.
5. Suggested-theme-on-mode-switch behaves as suggestion only, tested. STATUS.md updated.

## Out of scope

Spatial branch/barehands (FR-SKIN-4, FR-MON-3 — backlog), HoloLens, themes beyond the second pack, formal plugin-spine spec for face/theme types (FR-CAP-5 — it now *has* its two examples; write the spec in Sprint 10 alongside the other plugin types or note readiness in STATUS.md).

## Handoff notes for the next agent

FR-CAP-5's "second real example" condition is now met for face and theme plugin types — flag that in STATUS.md so Sprint 10 picks it up. Document the presentation-bridge event derivation; the backlogged spatial branch will consume the same bridge.
