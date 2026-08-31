# Sprint 0 — Groundwork & Verification

**Status:** Not started
**PRD phase:** pre-Phase 1
**Requirements:** NFR-1, NFR-5, NFR-6 (default choice), decisions.md open items 1–3, event-schema action from decisions.md ("Retiring Hermes as jarvis_ai's brain")
**Prerequisites:** none — this is the first sprint.

## Goal

Clear every "verify before build" item so no later sprint is built on an assumption, and put down the small amount of scaffolding (repo layout, event schema v0, dev environment) that every later sprint consumes. **No product code beyond scaffolding is written in this sprint.**

## Tasks

### T0.1 — License audit (NFR-1, decisions.md "AGPL exposure")
- Read the actual `LICENSE` file in each source repo: `kalbry/Agentic-Distributable-Teams`, `kalbry/jarvis_ai`, `kalbry/backtalk`, `kalbry/barehands`, `kalbry/fullstack-agent`, `kalbry/ai-memory-vault`, `kalbry/ai-visualizer`, NousResearch `hermes-agent`, `msitarzewski/agency-agents`, `Shubhamsaboo/awesome-llm-apps`.
- Record each verified license in a table in `docs/licenses.md`, with the date checked and a link/commit ref.
- Write up the AGPL question specifically: which planned components derive from AGPL code, what obligations attach while this is a single-operator personal build, and what would change if it were ever offered to another person. This is analysis for the owner's decision, not legal advice — flag it for the owner to confirm.
- Move the AGPL item and the ADT-license item in `decisions.md` from Open to Settled (or escalate to the owner if ADT's license is restrictive — that blocks Sprint 1).

### T0.2 — Verify pre-existing infrastructure candidates (NFR-5)
- Check each reuse candidate listed in the [operator profile](../operator-profile.md)'s "Pre-existing infrastructure" table against current reality: live or not, shaped as described or not. If the table is empty for this deployment, mark this task n/a and move on.
- These checks require access the owner has; if an agent can't reach an item, record exactly what needs checking and hand the checklist to the owner via STATUS.md — do not guess.
- Update the profile's Verified column and `decisions.md` with findings. Any capability sprint that would have pointed at unverified infra points at nothing until this closes.

### T0.3 — Coordinator event schema v0 (decisions.md open item 4)
- Define the event schema the Coordinator will emit and everything else (HUD, voice layer, Kanban board, future spatial relay) will consume. Deliverable: `docs/event-schema.md` + `docs/event-schema.v0.json` (JSON Schema, same style as `mode-manifest.schema.json`).
- Minimum event kinds, from PRD requirements: `plan.proposed`, `plan.step.started/finished`, `gate.requested` (with digest, capability tag, mode id, posture), `gate.approved/denied` (with approver + channel), `gate.reversal.scheduled/executed` (containment, FR-GOV-4), `task.state.changed` (8-column lifecycle values from FR-MON-2), `mode.switched`, `run.completed` (with evidence-bundle ref, FR-MEM-1), `stop.requested` (HUD STOP button).
- Every event carries: monotonic id, timestamp, mode id, schema version. Consumers pin a version.
- Move the corresponding decisions.md item to Settled.

### T0.4 — Repo scaffolding & dev environment
- Choose and record (in decisions.md) the primary implementation language/runtime, defaulting to whatever ADT's Coordinator is written in, since it's ported "largely as-is" (PRD §7).
- Lay out the top-level source tree: `coordinator/`, `modes/`, `vault/` (attach point), `hud/`, `voice/`, `faces/`, `themes/`, `workers/`, plus `tests/`. Empty packages with READMEs are fine.
- Set up: dependency manifest, formatter/linter config, test runner, and a CI workflow that runs lint + tests on push. Local Postgres **or** SQLite for the ledger per NFR-6 — pick SQLite as day-one default unless ADT's schema makes that costly; record the choice.

### T0.5 — Source-mechanism extraction survey (NFR-3)
- For each mechanism named in PRD §7's traceability table, locate the actual files in the source repo that implement it and record path + brief notes in `docs/source-map.md`. This is a reading exercise that de-risks every later porting sprint; time-box it and note anything that looks harder to extract than the PRD assumes.

## Exit criteria

1. `docs/licenses.md` exists with every source license verified or explicitly marked "could not verify — owner action needed".
2. `decisions.md` open items 1 (AGPL), and the ADT-license half of it, are resolved or escalated; every operator-profile infrastructure candidate (NFR-5) has verified findings or an owner checklist; the event-schema item is Settled.
3. `docs/event-schema.md` + `docs/event-schema.v0.json` committed; schema validates its own examples.
4. CI runs green on the scaffolded repo (lint + empty test suite).
5. `docs/source-map.md` exists covering every row of PRD §7.
6. STATUS.md updated per the handoff protocol.

## Out of scope

Any planner, gate, or capability code. Any contact with Tailscale/NATS. Fixing anything found broken in the operator's pre-existing infrastructure (record it; don't repair it).

## Handoff notes for the next agent

Sprint 1 ports ADT's Coordinator. Before starting it, read `docs/source-map.md`'s ADT rows and the settled language/runtime decision. If T0.2 ended as an owner checklist, Sprint 1 can still proceed — nothing in it touches that infra.
