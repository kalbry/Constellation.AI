# Sprint 1 — Coordinator Core

**Status:** Not started
**PRD phase:** 1 ("Coordinator on one machine only")
**Requirements:** FR-GOV-1, FR-GOV-2 (grounding half), FR-GOV-3, FR-GOV-4, FR-CAP-1, FR-MEM-1 (ledger lane), NFR-6
**Prerequisites:** Sprint 0 exit criteria (specifically: ADT license verified, event schema v0, runtime decision, source map).

## Goal

One Coordinator process on one machine that can take a request, plan it with capability grounding, fire a digest-bound approval gate, execute, and write an audited record — end to end on **two real capabilities**. Local Postgres/SQLite, no Tailscale, no NATS, no modes yet (mode scoping arrives in Sprint 2; build the seams for it now).

This is the spine of the whole project. Everything later hangs off what this sprint gets right.

## Tasks

### T1.1 — Port ADT's coordination substrate (FR-GOV-1, NFR-6)
- Adapt (per NFR-3: copy-and-adapt, header comments citing source) ADT's Coordinator skeleton: task/lease/audit schema on the Sprint-0-chosen local DB, and the run loop.
- Strip or stub anything mesh-related (Tailscale, NATS, worker dispatch) behind interfaces — the decisions.md "scaffolded, not activated" call means the seams exist but nothing distributed installs or runs.

### T1.2 — Capability registry (FR-CAP-1)
- Port ADT's capability registry: capabilities register with an id, a tag, a description, and an executable binding. Include the `modes` membership field on tags now (empty/global until Sprint 2) so FR-GOV-2's "mode-scoping for free" lands without schema churn.
- Implement the two seed capabilities used for end-to-end proof. Suggested (adjust to what's genuinely useful to the operator): a read-only one (e.g. `calendar.read` or a filesystem/notes query) and a state-changing one (e.g. `notes.write` or sending a test notification) so both gate postures get exercised.

### T1.3 — Planner with grounding (FR-GOV-2)
- Port ADT's LangGraph planner with the swappable `PlannerBrain` interface intact (FR-LLM-1 formalizes it later; don't hard-wire a provider now). Configure one working brain (whatever the operator has keys/local models for).
- Grounding: the planner must refuse to propose a step whose capability isn't in the registry. Test this with a prompt that begs for an unregistered capability.

### T1.4 — Approval gates (FR-GOV-3, FR-GOV-4)
- Port ADT's digest-bound approval pattern: the thing approved is a digest of the exact action; checked before execution and re-checked after (result verified against what was approved).
- Two distinct gate types from day one: **mutation** and **containment**. Containment carries the hard-capped auto-reversal with a watchdog on every code path — port that as-is from ADT even though no real containment capability exists yet; prove it with a synthetic containment action (e.g. touch a file, watch the watchdog revert it at the cap).
- Approval surface for this sprint is the terminal (y/n on a rendered digest). The HUD replaces the surface in Sprint 5; the gate mechanism it fronts must not change.

### T1.5 — Event stream (Sprint 0 schema)
- The Coordinator emits every event kind in `docs/event-schema.v0.json` over a local bus (simplest thing that works: an append-only stream consumers can tail — file, SQLite table, or lightweight pubsub). Validate emissions against the schema in tests.

### T1.6 — Ledger & evidence (FR-MEM-1, ledger lane)
- Every completed run writes an evidence bundle (ADT's shape: what was planned, what was approved, what executed, signed/hashed) referenced from the audit table. The personal-vault lane is Sprint 4; only the ledger lane lands here.

### T1.7 — Operator entry point
- A minimal CLI/REPL: submit a request, watch plan + gate + result. This is scaffolding for testing, not a product surface.

## Exit criteria

1. Demo script (commit it as `scripts/demo-sprint1.*`): a request that plans across both seed capabilities, fires a confirm gate on the state-changing step, executes on approval, and lands an evidence bundle — run end to end.
2. A request needing an unregistered capability is refused at planning, with a test proving it.
3. A denied gate blocks execution; a tampered digest (action differs from what was approved) blocks execution — both tested.
4. Synthetic containment action auto-reverses at its cap with the watchdog, tested including the "approver walked away" path.
5. All emitted events validate against event-schema v0, tested.
6. Gate tests are in CI and green. STATUS.md updated.

## Out of scope

Modes, vault, HUD, voice, themes, Hermes, any second machine, model routing beyond one working brain.

## Handoff notes for the next agent

Sprint 2 layers modes onto this. The seams it needs from you: capability tags carrying a (currently unused) mode-membership field, gate posture as a parameter rather than a constant, and planner context assembly going through one function that Sprint 2 can scope. If any of those got built differently, say so in STATUS.md explicitly.
