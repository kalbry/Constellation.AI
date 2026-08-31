# Sprint 9 — Hermes Worker Enrollment

**Status:** Not started
**PRD phase:** 8 (partial — the enrollment protocol, on the same machine; second-machine activation stays deferred)
**Requirements:** FR-WORK-2, FR-WORK-3, FR-GOV-6, FR-MODE-7, FR-MON-2
**Prerequisites:** Sprint 2 (modes, credential pools) and Sprint 5 (event stream/HUD) exit criteria. Sprint 7 strongly recommended first so all five modes' credential pools exist before Hermes touches any of them.

## Goal

Hermes joins as what decisions.md settled it must be: **a registered ADT worker, never the brain.** It provides four capabilities — messaging gateway (registration only; surface work is backlogged), Kanban operations, sandboxed code execution (its terminal backends), and skill authorship — registered, routed to, and audited like any other worker. It enrolls through ADT's prove-your-claims onboarding even though it's running on the same machine. Exactly one gate governs any Hermes-backed action, and it is always ADT's.

The Kanban capability powers **Monitor B — Constellation** (FR-MON-2), fed by the Coordinator's event stream.

## Tasks

### T9.1 — Worker interface & onboarding (FR-WORK-3)
- Stand up ADT's worker registration/onboarding path (Sprint 1 left the seam): a candidate worker claims capabilities and must prove each with sealed evidence before a human approves adding it to the roster. Run Hermes through it for all four claimed capabilities; the owner approves the roster addition through a normal gate.
- Same-machine is fine; the protocol is the deliverable. No Tailscale/NATS — local transport behind the existing worker-dispatch interface.

### T9.2 — Hermes configuration as worker (FR-WORK-2, FR-GOV-6)
- Run hermes-agent configured as a capability provider: its own approval prompts and DM pairing **disabled or forced auto-approve** for every action class ADT's gate covers. Enumerate those action classes explicitly in config, with a comment per line naming the ADT gate that owns it.
- Route the four capabilities through the registry with proper mode membership (e.g. Kanban ops global; code execution scoped to modes that need it; skill authorship scoped and gated per the mode's policy — it becomes FR-LEARN-1's muscle in Sprint 11).

### T9.3 — Per-mode profile & credential mapping (FR-MODE-7)
- Where a mode is backed by a Hermes profile, map manifest → profile: persona overrides → `SOUL.md`/model, capability scope → per-MCP-server enablement, data scope → isolated memory directory.
- **Credential/OAuth pools split explicitly per mode.** Hermes' default sharing must never be assumed: each mode-backed profile gets only its manifest's `credentialPoolId` pool. Test with a canary credential — reachable in its own mode's profile, absent from every other.

### T9.4 — Monitor B: Constellation board (FR-MON-2)
- Adopt Hermes' Kanban 8-column lifecycle (triage → todo → ready → running → blocked → review → done → archived) and parent-child dependency gating as the task state machine, rendered as a live map of in-flight tasks.
- Fed by the Coordinator's event stream only — the board is a projection, never a second source of truth. Writes (moving a card, un-blocking) are capabilities that round-trip through the Coordinator; the board's own state store, if any, is rebuildable from event replay.

## Exit criteria

1. Hermes on the roster with all four capabilities proven via sealed evidence bundles; the enrollment gate's approval is in the ledger.
2. One-gate test: a Hermes-executed, state-changing action fires exactly one approval (ADT's) — instrumented to catch any Hermes-side prompt firing. A deliberately re-enabled Hermes prompt makes the test fail (proving the test can catch it).
3. Credential canary test per T9.3 passes across all modes with Hermes profiles.
4. Monitor B renders live tasks through the 8-column lifecycle; a dependency-gated child stays blocked until its parent completes; the board rebuilds correctly from event replay after a refresh.
5. Killing Hermes degrades only its four capabilities; Coordinator, gates, HUD, voice all keep working. STATUS.md updated.

## Out of scope

Messaging-gateway user surface (FR-VOICE-4 — the capability registers; building out platform connections is backlog), second machine / Tailscale / NATS activation (FR-WORK-1 — backlog until a real MSP task needs it), Hermes self-evolution pipeline (feeds Sprint 11's design only).

## Handoff notes for the next agent

Sprint 11 uses `skill_manage`-style skill authorship registered here as the FR-LEARN-1 capture mechanism — note exactly how it's registered and gated. If any Hermes feature refused to run gate-less (couldn't disable a prompt), that's an FR-GOV-6 exception to document in decisions.md, not to work around silently.
