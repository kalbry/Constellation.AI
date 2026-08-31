# Sprint 5 — HUD Command Center

**Status:** Not started
**PRD phase:** 4 ("Bring over jarvis_ai's HUD, repointed at the Coordinator")
**Requirements:** FR-VOICE-2, FR-MON-1, FR-GOV-3 (approval surface), plus the STOP path
**Prerequisites:** Sprint 2 exit criteria (modes + event stream carrying mode ids). Can run in parallel with Sprints 3 and 4.

## Goal

The browser command center becomes the primary operator surface: live tool-call feed, approval cards, STOP button, mobile-ready — jarvis_ai's HUD, with its Hermes Sessions-API/SSE dependency **fully removed** and replaced by the Coordinator's event stream (schema v0). A visible current-mode badge from the first render (FR-MON-1's badge requirement lands now even though the full Persona face waits for Sprint 8).

decisions.md settled this direction ("Hermes: worker, never brain — the HUD swaps its Hermes dependency early"); this sprint is that swap.

## Tasks

### T5.1 — Port the HUD shell (jarvis_ai, MIT per Sprint 0 audit)
- Bring over the HUD frontend: live feed, approval cards, STOP, `/api/summon` multi-screen broadcast, Machines panel (the panel can render its single local machine; it's the FR-MON-4 seam, not active work).
- Delete/replace every read of Hermes' Sessions API or SSE shape. The HUD consumes exactly one source of truth: the Coordinator event stream, pinned to schema v0 (FR-VOICE-2).

### T5.2 — Event stream transport
- Give the Coordinator's local bus a serving edge the browser can consume (SSE or WebSocket — pick, record in decisions.md). Replay-from-id on reconnect so a refreshed HUD rebuilds current state from the stream, not from a second state store.

### T5.3 — Approval cards as a gate surface (FR-GOV-3)
- `gate.requested` renders a card: the digest's action description, capability tag, mode badge, posture, and approve/deny. The response goes back to the *same* gate mechanism Sprint 1 built — the terminal y/n and the HUD card are two fronts on one gate, and an approval on either resolves the request everywhere (test this).
- Card wording can later be themed (FR-GOV-5); structure the copy as strings a theme can replace, with the digest content itself never theme-editable.

### T5.4 — STOP (stop.requested)
- The STOP button emits `stop.requested`; the Coordinator halts in-flight plan execution at the next safe point, cancels pending gates, and emits the resulting state changes. Containment reversals in flight are **not** cancelled by STOP (the watchdog's guarantee survives, FR-GOV-4) — document and test this interaction.

### T5.5 — Mode badge & switch (FR-MON-1)
- Current mode always visible; `mode.switched` updates it live. Switching modes from the HUD is allowed and goes through the same switch operation as the CLI.
- Mobile layout check: feed + cards + STOP usable on a phone-width viewport (jarvis_ai claims mobile-ready; verify after the repoint).

## Exit criteria

1. Full Sprint 1 demo flow driven entirely from the HUD: watch the plan, approve on a card, see the result — no terminal needed.
2. Zero references to Hermes APIs anywhere in the HUD code (grep-able, asserted in CI).
3. Dual-surface gate test: approval on HUD resolves the terminal prompt and vice versa; a denied card blocks execution.
4. STOP halts a multi-step plan mid-flight, tested; a scheduled containment reversal still executes after a STOP, tested.
5. Refresh/reconnect rebuilds HUD state from event replay. Mode badge correct across switches.
6. Usable on phone-width viewport (screenshot committed under `docs/examples/`). STATUS.md updated.

## Out of scope

Voice (Sprint 6), the persona face and themes (Sprint 8), Kanban/Constellation board (Sprint 9 alongside Hermes), second-machine dashboard reach (FR-MON-4 — backlog until a second machine exists).

## Handoff notes for the next agent

Sprint 6 (voice) sits upstream of the planner and uses the HUD to display the echo-and-quarantine audit; Sprint 8 mounts the face beside this HUD; Sprint 9's Kanban board consumes the same stream. Note in STATUS.md: the transport choice, the replay mechanism's location, and where card copy strings live (Sprint 8 themes them).
