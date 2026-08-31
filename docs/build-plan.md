# Constellation Harness — Build Plan

**Derived from:** [PRD.md](PRD.md) (Draft v0.1) and [decisions.md](decisions.md)
**Status:** Active plan — pre-implementation
**Last updated:** 2026-08-31

This is the execution plan for the PRD. The PRD says *what* must exist; this document says *in what order, in what increments, and with what exit criteria*. The PRD's [Phased Delivery Plan (§9)](PRD.md#9-phased-delivery-plan) is the authoritative sequencing; this plan slices those phases into sprints small enough that one agent (human or AI) can pick one up, finish it, and hand off cleanly.

If this plan and the PRD ever disagree on a requirement, **the PRD wins**. If they disagree on sequencing, this plan wins (it's newer and more granular). Settled architectural calls in [decisions.md](decisions.md) are not re-litigated here or in any sprint.

---

## 1. How the plan is organized

- **Sprints** are dependency-ordered work packages, not calendar weeks. Each lives in [`docs/sprints/`](sprints/) as a self-contained brief: goal, requirements covered, prerequisites, tasks, exit criteria, and handoff notes. A sprint is "achievable" in the sense that it has a single coherent goal and a demonstrable end state — not that it fits a fixed number of days.
- **Milestones** group sprints into states worth pausing at (see §4).
- **The backlog** ([backlog.md](backlog.md)) holds every P2 / deferred requirement so sprints stay clean. Nothing in the backlog blocks a milestone.
- **The operator profile** ([operator-profile.md](operator-profile.md)) holds everything specific to *this* deployment's operator — their expected modes, pre-existing infrastructure, line-of-business systems. The plan and sprints reference the profile rather than naming personal infrastructure directly, so another adopter swaps one file, not the plan. A sprint naming something operator-specific inline is a layering bug.
- **Handoff** between agents/sessions follows [`docs/handoff/README.md`](handoff/README.md). Current state always lives in [`docs/handoff/STATUS.md`](handoff/STATUS.md).

## 2. Ground rules carried into every sprint

These come straight from the PRD/decisions and bind all sprints:

1. **One gate, always ADT's.** No sprint may introduce a second approval mechanism or let a skin/mode/learned procedure touch gate logic (FR-GOV-1/3/5, FR-LEARN-4, decisions.md design principle).
2. **Copy-and-adapt, not import** (NFR-3). Source repos contribute named mechanisms; nothing is vendored wholesale. Every adapted file notes its source repo in a header comment.
3. **Partition isolation is structural** (FR-MODE-6, NFR-2). Mode data walls are real folder/schema separation from day one, never a filter.
4. **Single machine first** (G3/G4). No Tailscale, NATS, or worker enrollment until a sprint's brief explicitly calls for it (Sprint 9 is the first that may).
5. **Licensing gate** (NFR-1). AGPL-derived code (backtalk, barehands, fullstack-agent) may be used in this personal build, but the Sprint 0 license audit must be complete before any sprint combines AGPL code into the running service, and the project must not be offered to others until the audit's conclusion allows it.
6. **Requirement traceability.** Every sprint task cites the FR/NFR it serves. Work that serves no requirement goes to the backlog or doesn't happen.

## 3. Sprint sequence

Dependency-ordered. A sprint may start only when its prerequisites (listed in its brief) are met — usually the exit criteria of earlier sprints.

| Sprint | Title | PRD phase(s) | Key requirements | Unlocks |
|---|---|---|---|---|
| [0](sprints/sprint-00.md) | Groundwork & verification | pre-1 | NFR-1, NFR-5, decisions.md open items | Everything |
| [1](sprints/sprint-01.md) | Coordinator core | 1 | FR-GOV-1..4, FR-CAP-1, FR-MEM-1 (ledger), NFR-6 | S2+ |
| [2](sprints/sprint-02.md) | Mode system v1 (Personal + MSP) | 2 | FR-MODE-1/2/6, FR-GOV-2/3 | S3, S4 |
| [3](sprints/sprint-03.md) | Mode discovery interview | 2 | FR-MODE-3/4/5 | S7 |
| [4](sprints/sprint-04.md) | Memory vault | 3 | FR-MEM-1/2/3 | S7, S11 |
| [5](sprints/sprint-05.md) | HUD command center | 4 | FR-VOICE-2, FR-MON-1, event schema | S6 |
| [6](sprints/sprint-06.md) | Voice loop | v1 voice | FR-VOICE-1/3, FR-GOV-7 | M2 |
| [7](sprints/sprint-07.md) | Remaining modes & boundary hardening | 5 | FR-MODE-5 (exercised), NFR-2 | M2 |
| [8](sprints/sprint-08.md) | Faces & theme packs | 6 | FR-SKIN-1/2/3, FR-GOV-5 | M2 polish |
| [9](sprints/sprint-09.md) | Hermes worker enrollment | 8 (partial) | FR-WORK-2/3, FR-GOV-6, FR-MODE-7, FR-MON-2 | S10 |
| [10](sprints/sprint-10.md) | Model routing & capability spine | 7-9 (partial) | FR-LLM-1/2/3, FR-CAP-2/3 | S11 |
| [11](sprints/sprint-11.md) | Learning loop | 10 | FR-LEARN-1/2/4 | M3 |

Deferred past all sprints (see [backlog.md](backlog.md)): second-machine/Tailscale activation, barehands spatial board, HoloLens, messaging gateway (FR-VOICE-4), reflexive self-healing (FR-LEARN-3), agency-agents seed catalogs (FR-CAP-4), multi-model teams (FR-LLM-4), formal non-mode plugin specs (FR-CAP-5 waits for second examples).

### Dependency graph

```
S0 ──► S1 ──► S2 ──┬─► S3 ──────────┐
                   ├─► S4 ──────────┤
                   └─► S5 ──► S6    ├─► S7 ──► (M2)
                          │         │
                          └─► S8    │
S2 + S5 ────────────────────► S9 ──► S10 ──► S11 ──► (M3)
```

S3, S4, S5 can proceed in parallel once S2 lands. S8 needs S5's HUD. S9 needs S2's modes (credential pools) and S5's event stream (Kanban feed). S11 comes last by PRD phase 10's own ordering: capture needs real modes; consolidation needs real execution history.

## 4. Milestones

- **M1 — Governed core** (after S2): a plan can be proposed, grounded against the registry, gated, executed, and audited on one machine, in two modes with a real data wall between them. This is the smallest state in which the project's central claim (one Coordinator, mode-scoped policy, one gate mechanism) is demonstrably true.
- **M2 — Usable daily** (after S7; S8 recommended): the operator can talk to it, see it, approve from the HUD, and run all five of their real modes. This is the "it replaced the five hats" moment.
- **M3 — Full v1** (after S11): learning capture and consolidation live, model routing by privacy tier, Hermes enrolled as a worker. Everything P0/P1 in the PRD except explicitly deferred items.

## 5. Definition of Done (all sprints)

A sprint is done when, and only when:

1. Every exit criterion in its brief is demonstrably met (a command to run or a check to perform is listed with each).
2. All new behavior has automated tests where testable; gate behavior **always** has tests (a gate regression is the one class of bug this project cannot tolerate).
3. `docs/handoff/STATUS.md` is updated: sprint marked done, deviations noted, next sprint's blockers named.
4. Any decision made mid-sprint is recorded in [decisions.md](decisions.md) (settled) or carried as an open item — never left implicit in code.
5. The sprint's brief is updated in place if reality diverged from the plan (the brief must describe what was actually built).
6. Work is committed and pushed with the sprint number in the commit message (e.g. `S2: enforce vault partition wall`).

## 6. Risk register

| Risk | Impact | Mitigation | Owned by |
|---|---|---|---|
| AGPL exposure on the combined service (NFR-1) | Blocks ever sharing the build | S0 license audit before any AGPL code is combined; conclusion recorded in decisions.md | Sprint 0 |
| ADT license unverified | Could invalidate the entire governance substrate plan | S0 reads ADT's actual LICENSE file; escalate to owner immediately if restrictive | Sprint 0 |
| Pre-existing infrastructure not as remembered (NFR-5) | Capabilities built against phantom infrastructure | S0 verifies every reuse candidate listed in the [operator profile](operator-profile.md); nothing may point at unverified infra. Empty profile table ⇒ risk n/a | Sprint 0 |
| Source repos' mechanisms harder to extract than expected (NFR-3) | Sprint scope blowout | Each porting sprint starts with a time-boxed extraction spike; if a mechanism won't lift cleanly, reimplement its contract instead and note it in STATUS.md | Each sprint |
| Hermes gate duplication (FR-GOV-6) | Two gates on one action = ambiguous authority | S9 exit criteria include a test that a Hermes-backed action fires exactly one (ADT) gate | Sprint 9 |
| Credential pool bleed across modes (FR-MODE-7, NFR-2) | MSP client data / personal data cross-contamination | Explicit `credentialPoolId` required by schema; S7 adds a boundary-verification check run at every mode switch | Sprints 2, 7, 9 |
| Coordinator event schema churn | HUD, voice, Kanban, spatial all consume it | Schema defined in S0 (it's an open decision), versioned from v0; consumers pin a version | Sprint 0 |
| Solo-operator bus factor | Any agent must be able to resume | Handoff protocol (docs/handoff/) is mandatory, enforced by Definition of Done #3 | All |

## 7. Working agreements for agents

- Read [`CLAUDE.md`](../CLAUDE.md), then [`docs/handoff/STATUS.md`](handoff/STATUS.md), before doing anything.
- One sprint (or a named slice of one) per working session where possible. Don't start a second sprint's tasks because the first is blocked — record the blocker and stop.
- Never mark a PRD requirement satisfied without naming the test or check that proves it.
- End every session with the handoff checklist in [`docs/handoff/README.md`](handoff/README.md), even mid-sprint.
