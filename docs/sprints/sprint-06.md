# Sprint 6 — Voice Loop

**Status:** Not started
**PRD phase:** v1 voice (FR-VOICE block; PRD lists FR-VOICE-1 as P0)
**Requirements:** FR-VOICE-1, FR-VOICE-3, FR-GOV-7
**Prerequisites:** Sprint 5 exit criteria (the HUD displays the echo audit and remains the approval surface).

## Goal

Talk to it. One voice daemon — backtalk's local Whisper STT + Kokoro/ElevenLabs TTS, barge-in aware — feeding the same Coordinator the HUD fronts. Before any voice-originated request reaches the planner, the system echoes back a structured audit of what it heard and proceeds only after confirmation (`thinking-out-loud`'s echo-and-quarantine), upstream of — never instead of — the approval gate.

**License note:** backtalk is AGPL-3.0-or-later. Sprint 0's audit conclusion governs how it's combined; default posture is running the voice daemon as a separate service talking over the event bus (NFR-3 explicitly blesses this), which also keeps the boundary clean.

## Tasks

### T6.1 — Voice daemon (FR-VOICE-1)
- Adapt backtalk's loop as a standalone daemon: local Whisper STT in, TTS out (Kokoro local default; ElevenLabs optional per config), barge-in awareness preserved.
- The daemon talks to the Coordinator over its serving edge (same transport family as the HUD), submitting transcripts and receiving speakable events. It holds no planning logic and no gate logic.

### T6.2 — Echo-and-quarantine (FR-GOV-7, FR-VOICE-3)
- Implemented in this layer, before any transcript reaches the planner. On a voice request the system composes and speaks/displays a structured audit: the request as understood, locked decisions it implies, and anything **inferred rather than stated, clearly marked as inferred**. The transcript is quarantined until the operator confirms.
- Confirmation can be spoken or tapped on the HUD (the audit renders there too). On correction, re-echo; on abandon, nothing reaches the planner.
- This step is upstream of gating: a confirmed voice request still hits every gate its plan deserves. Test that a voice-confirmed state-changing request still fires its approval card.

### T6.3 — Speakable event policy
- Decide which Coordinator events get voiced (gate requests and completions: yes; every plan step: no — configurable). Approval by voice for gates is allowed only where the mode's posture is `confirm`; `always-approve`-listed actions require the HUD/terminal card explicitly (a spoken "yes" is too cheap for the highest tier — record this call in decisions.md if the owner disagrees).

### T6.4 — Mode awareness
- Voice announces mode switches and prefixes gate readouts with the mode when it isn't the active default. Persona tone overrides (manifest `personaOverrides.tone`) may color phrasing once themes exist; for now plain.

## Exit criteria

1. End-to-end voice demo: spoken request → echo audit (with an inferred item, marked as such) → spoken confirmation → plan → gate card fires → approve → spoken completion. Recorded transcript committed under `docs/examples/`.
2. Quarantine test: an unconfirmed or corrected transcript never reaches the planner (assert on the event stream — no `plan.proposed` follows).
3. Voice confirmation never substitutes for a gate: tested per T6.2.
4. Barge-in works: speaking over TTS halts playback and is captured.
5. Daemon runs as a separate process; killing it leaves Coordinator + HUD fully functional. STATUS.md updated.

## Out of scope

Messaging-gateway surfaces (FR-VOICE-4, P2 — backlog), wake-word tuning beyond backtalk's stock behavior, voice-driven mode discovery (text interview remains fine), theme voice lines (Sprint 8).

## Handoff notes for the next agent

Sprint 8's theme packs carry voice lines/boot audio — note where TTS phrasing strings live so themes can swap them. If the echo-audit composer is at all coupled to the planner's request format, flag it; Sprint 7 adds modes whose requests will stress it.
