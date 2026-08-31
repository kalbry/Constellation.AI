# Constellation Harness — Product Requirements Document

**Repo:** kalbry/Constellation.AI
**Status:** Draft v0.1 — derived from architecture discussion, not yet implemented
**Owner:** Bryan (kalbry)
**Last updated:** 2026-08-31

This PRD is the build spec that follows from a repo-review discussion (see [Source Material](#source-material--provenance) below). Every requirement here traces back to a real, working mechanism in one of the source repos, or to a gap the discussion identified and closed on purpose. Where the discussion left something open, it's carried into [Open Decisions & Risks](#open-decisions--risks) rather than guessed at here.

---

## 1. Vision

Constellation is a single modular agent harness that replaces five separate hats — personal assistant/secretary, financial planner, MSP sysadmin, day-job coordinator, and revenue-stream researcher — with one Coordinator, one memory system, and one capability registry, switched between by **mode**, not by running five different agents.

It should look and sound like "Jarvis" (or Batcomputer, Ultron, or HAL, interchangeably), be controllable by voice and by a browser command center, run on one machine today with room to add more machines and a real spatial display (a HoloLens 2) later, and get measurably better over time at the specific things it's asked to do — without ever getting a pass on stopping to ask before it acts on anything consequential.

## 2. Goals and Non-Goals

**Goals**

- G1 — One Coordinator governs every mode; modes differ in scope and policy, never in the underlying approval mechanism.
- G2 — The presentation layer (theme, face, voice, monitor layout) is fully swappable without touching what any gate approves.
- G3 — The system runs correctly on one machine, on day one, with no distributed infrastructure required to be useful.
- G4 — Distributed operation (a second machine, a fleet of workers) is a scope expansion, not a rewrite, when it's actually needed.
- G5 — The system captures what it learns and gets better at recurring work, only ever through a human-reviewed proposal, never a silent self-edit.
- G6 — Every mechanism is adopted from a real, working precedent in a source repo wherever one exists; new work is limited to what's genuinely missing.

**Non-Goals (for v1)**

- NG1 — A live, multi-machine agent fleet. Deferred until a specific MSP task needs a second machine (see [Phased Delivery Plan](#9-phased-delivery-plan)).
- NG2 — HoloLens integration as a v1 deliverable. It's the intended long-term endpoint for the Spatial monitor, not a first-slice requirement.
- NG3 — A polished, ship-to-other-people product. This is being built for one operator first; the plugin/manifest schemas are designed so that door isn't closed, not so it's walked through immediately.

## 3. Source Material & Provenance

Six sources fed this design. None is imported wholesale — each contributes specific, named mechanisms.

| Source | License | What it contributes |
|---|---|---|
| `kalbry/fullstack-agent` (+ `ai-memory-vault`, `backtalk`, `ai-visualizer`, `barehands`) | AGPL-3.0-or-later (backtalk, barehands, fullstack-agent) · CC BY-SA 4.0 (ai-memory-vault) · MIT (ai-visualizer) | Memory-as-markdown ("AI Priming"), the Jobs concept, the voice loop, the four-face plugin contract and its 3-file signal bus, barehands' spatial board and media-jail security boundary |
| `kalbry/jarvis_ai` | Not stated in README — verify | The browser HUD/command-center: live tool-call visibility, approval cards, STOP button, `/api/summon` multi-screen broadcast, a Machines panel |
| `kalbry/Agentic-Distributable-Teams` (ADT) | Not stated in README shared — verify `LICENSE` | The entire governance/coordination substrate: Tailscale mesh, NATS JetStream + Postgres, LangGraph planner with swappable brain, capability-grounded planning, reputation routing, mutation/containment gates with guaranteed reversal, Discord approval surface, ephemeral Citrix workers |
| NousResearch `hermes-agent` | Check upstream | Messaging gateway (20+ platforms), Bot Mode (per-profile model/memory/skills/MCP), the Kanban multi-agent board, the multi-profile Web Dashboard, MCP integration, 7 terminal backends, `execute_code` programmatic tool calling, `skill_manage` live skill authorship, the `hermes-agent-self-evolution` offline pipeline |
| `msitarzewski/agency-agents` | MIT | 273 specialist agent personas across 19 divisions; a Hermes "lazy-router" plugin pattern (search/inspect/load over an on-disk catalog); a one-definition/many-target converter pipeline; an XR Interface Architect persona used as spatial-UI design reference |
| `Shubhamsaboo/awesome-llm-apps` | Apache-2.0 | `thinking-out-loud` (echo-and-quarantine before acting on voice), `self-improving-agent-skills` (Executor/Analyst/Mutator optimization loop), `advisor-orchestrator-worker` (budgeted three-tier model team), always-on agents' dry-run-by-default posture, an independent MCP-router confirmation |

**Full discussion record:** the [architecture discussion document](https://claude.ai/code/artifact/8267d07d-e6a8-4f47-bab8-989d71cf979e) this PRD is built from carries the reasoning, diagrams, and worked interview transcripts behind every requirement below. Treat it as the design rationale; treat this PRD as what actually has to get built.

## 4. System Overview

Seven layers, top to bottom, plus one cross-cutting spine:

```
Theme packs               (cosmetic — palette, face variant, voice lines, boot audio)
Visual presence           (persona face + fleet view; optional Spatial branch → HoloLens 2)
Voice & command interface (one voice daemon + one browser HUD, mobile-ready)
Memory                    (Personal vault [what it knows] + Durable task ledger [what it did])
Coordinator / planner     (LangGraph planning, swappable model brain, mode-scoped gates)
Worker / agent nodes      (optional — add when a task needs one; Hermes runs here, not as brain)
Secure fabric             (Tailscale + NATS + Postgres; all three run fine solo)
──────────────────────────────────────────────────────────────────────────────
Plugin spine: capability · mode · face · theme · model-provider
```

A dashed line separates the Coordinator (single-machine, day one) from the Worker layer and Secure fabric (added only once a real task needs a second machine).

## 5. Functional Requirements

Each requirement has a priority: **P0** (required for the first working slice), **P1** (required for the full v1 vision), **P2** (explicitly deferred, scoped for later).

### 5.1 Mode System

| ID | Priority | Requirement |
|---|---|---|
| FR-MODE-1 | P0 | A mode is defined by a manifest with exactly five fields: **Identity** (id, display name, one-line description), **Capability scope** (which registered capability tags ground the planner), **Data scope** (which vault partitions/external sources are in context), **Approval policy** (a default posture — freely / confirm / always-approve — plus named exceptions), **Persona overrides** (optional: tone, greeting, suggested theme). |
| FR-MODE-2 | P0 | A mode manifest is implemented as an enriched ai-memory-vault Job note (one master note + a data-scope wall + an approval policy), not a new file type or a new subsystem. |
| FR-MODE-3 | P0 | Mode setup is driven by open discovery questions ("what fills your time," "what would be risky to get wrong"), never a fixed menu of professions. The system proposes a mode breakdown from the answers and confirms it with the user before creating anything. |
| FR-MODE-4 | P0 | Two axis questions are asked once, before any mode discovery: **Deployment shape** (stay local vs. leave room for distribution — reserves an inert machine-identity slot, installs nothing) and **Domain scope** (personal / work / creative / a mix — fixed, coarse, always-separate top-level buckets). |
| FR-MODE-5 | P1 | "Add a mode" / "edit mode X" is a standing command available indefinitely, not a first-run-only step, walking the same open questions as initial discovery. |
| FR-MODE-6 | P0 | A mode's data scope is enforced as real partition isolation (separate vault folders or a strict tag scheme), not a filter applied after the fact. |
| FR-MODE-7 | P1 | Where a mode is backed by a Hermes worker instance, its manifest maps onto a Hermes profile: `SOUL.md`/model → persona overrides, per-MCP-server enablement → capability scope, isolated memory directory → data scope. Credential/OAuth pools must be split explicitly per mode — they are **not** isolated by Hermes' own default and must never be assumed to be. |

### 5.2 Coordinator, Planning & Governance

| ID | Priority | Requirement |
|---|---|---|
| FR-GOV-1 | P0 | One Coordinator process owns planning, capability grounding, and every approval gate, regardless of which mode, skin, or model is active. |
| FR-GOV-2 | P0 | The planner (ADT's LangGraph planner, brain swappable) refuses to propose any step using a capability not currently registered. Capability tags carry mode membership, giving mode-scoping for free from the existing grounding step. |
| FR-GOV-3 | P0 | Every gated action goes through ADT's digest-bound approval pattern (checked before and after execution). A mode's approval policy sets *when* a gate fires (freely / confirm / always); it can never disable *that* a gate exists. |
| FR-GOV-4 | P0 | Mutation actions (state-changing) and containment actions (e.g., blocking an IP) use separate, explicit gates. Containment carries a hard-capped auto-reversal with a watchdog on every code path, ported as-is from ADT. |
| FR-GOV-5 | P0 | A skin/theme can reword how a permission check is phrased. It can never change whether one fires. |
| FR-GOV-6 | P1 | Where a Hermes worker backs a capability, its own approval prompts and DM pairing are disabled or forced to auto-approve for any action ADT's gate already covers. Exactly one gate governs a given action, and it is always ADT's. |
| FR-GOV-7 | P1 | Before acting on any voice-originated request, the system echoes back a structured audit of what it heard — the request, locked decisions, and anything it is inferring rather than being told, clearly marked as inferred — and proceeds only after confirmation (adopted from `thinking-out-loud`). This runs upstream of, not instead of, the approval gate. |

### 5.3 Memory

| ID | Priority | Requirement |
|---|---|---|
| FR-MEM-1 | P0 | Two lanes, kept separate and cross-linkable: a **Personal vault** (ai-memory-vault — what the agent knows: notes, priming, Jobs/modes) and a **Durable task ledger** (ADT's Postgres + evidence bundles — what the agent did: runs, audit, signed evidence). |
| FR-MEM-2 | P0 | The vault is partitioned by mode from the start (see FR-MODE-6), never a single flat vault filtered after the fact. |
| FR-MEM-3 | P1 | A vault note may cite a ledger run ID; a completed run's evidence bundle may be promoted into a vault daily note. Cross-linking is additive, never a substitute for the partition wall. |

### 5.4 Voice & Command Interface

| ID | Priority | Requirement |
|---|---|---|
| FR-VOICE-1 | P0 | One voice daemon (backtalk's local Whisper STT + Kokoro/ElevenLabs TTS, barge-in aware) feeds one browser command center (jarvis_ai's HUD: live tool-call feed, approval cards, STOP button, mobile-ready). |
| FR-VOICE-2 | P0 | The HUD's event feed is repointed at the Coordinator's event stream. It does not depend on Hermes' Sessions API/SSE shape, even where a Hermes worker is running underneath. |
| FR-VOICE-3 | P1 | The echo-and-quarantine confirmation step (FR-GOV-7) is implemented in this layer, before any transcript reaches the planner. |
| FR-VOICE-4 | P2 | A messaging-gateway command surface (Telegram/Discord/Slack/etc., adapted from Hermes) is available alongside the HUD, for approvals and status checks away from a monitor. |

### 5.5 Visual Presence & Reskinning

| ID | Priority | Requirement |
|---|---|---|
| FR-SKIN-1 | P0 | A face is a folder implementing ai-visualizer's existing plugin contract: an `index.html` calling `AV.init()` and reading `AV.state`/`AV.env`/`AV.samples` off the shared signal bus. |
| FR-SKIN-2 | P0 | A theme pack bundles: a face variant, a color-token file, a short set of personality copy/voice lines, and an optional boot sound. Jarvis, Batcomputer, Ultron, and HAL each ship as one theme pack, switchable live or by config. |
| FR-SKIN-3 | P0 | Theme switching never touches gate logic (see FR-GOV-5). This is enforced by the plugin boundary, not by convention alone — a theme plugin has no access to the approval-gate code path. |
| FR-SKIN-4 | P2 | A Spatial branch, initially barehands (webcam hand-tracking), with the HoloLens 2 as the intended real endpoint once its LAN relay can subscribe to the Coordinator's event bus. Deferred past v1; see NG2. |

### 5.6 Multi-Monitor Mission Control

| ID | Priority | Requirement |
|---|---|---|
| FR-MON-1 | P0 | **Monitor A — Persona**: the active face, always carrying a visible current-mode badge. |
| FR-MON-2 | P1 | **Monitor B — Constellation**: a live map of in-flight tasks, fed by the Coordinator's existing event stream (never a second source of truth). Adopts Hermes' Kanban board's 8-column lifecycle (triage → todo → ready → running → blocked → review → done → archived) and parent-child dependency gating as the state machine. |
| FR-MON-3 | P2 | **Monitor C — Spatial**: barehands board today (task cards and approval requests as gesture-driven cards); HoloLens 2 is the target endpoint (see FR-SKIN-4). |
| FR-MON-4 | P1 | The Web Dashboard pattern (multi-profile switcher + Settings → remote gateway) is adopted as the template for one Coordinator's dashboard reaching a second machine's, ahead of any full worker-node enrollment. |

### 5.7 Capability Registry & Plugin Spine

| ID | Priority | Requirement |
|---|---|---|
| FR-CAP-1 | P0 | Capabilities are grounded against a live registry before a plan can use them (ADT's existing mechanism — no change). |
| FR-CAP-2 | P1 | MCP is adopted as the wire format for the capability plugin type. A third-party capability becomes "point at an MCP server," not a bespoke integration contract. |
| FR-CAP-3 | P1 | At scale, the registry is searched/inspected/loaded lazily (adopted from agency-agents' Hermes lazy-router: `search`, `inspect`, `load`, `delegate` as the fixed interface), never bulk-loaded into planning context. |
| FR-CAP-4 | P2 | Security, Finance, and Marketing/Sales/Product divisions from agency-agents' MIT-licensed catalog are adapted as seed capability content for MSP, Financial, and Revenue Research modes respectively. |
| FR-CAP-5 | P1 | Plugin types beyond mode (capability, face, theme, model-provider) are formally specified only once each has a second real example — per the discussion's own discipline against premature abstraction. Mode is specified now (five real examples already exist). |

### 5.8 Multi-LLM & Model Routing

| ID | Priority | Requirement |
|---|---|---|
| FR-LLM-1 | P0 | Model provider is a first-class plugin type, generalized from ADT's existing swappable `PlannerBrain` and Ollama specialist routing — Claude, a local Ollama model, and any future provider are interchangeable per persona, per task, or per privacy tier. |
| FR-LLM-2 | P0 | Least-privilege-by-environment governs model choice: anything touching production or secrets stays on a model with no external egress; everyday drafting can use any configured provider. |
| FR-LLM-3 | P1 | Reputation tracking (ADT's existing per-worker mechanism) extends to models: track whether a given model's output held up, not just whether a worker succeeded. |
| FR-LLM-4 | P2 | For any task requiring a multi-model team, adopt `advisor-orchestrator-worker`'s pattern: stateless worker briefs, a stronger model consulted only at plan-review and pre-delivery commitment points, and an explicit, never-silently-exceeded budget stated up front. |

### 5.9 Worker Nodes (including Hermes)

| ID | Priority | Requirement |
|---|---|---|
| FR-WORK-1 | P2 | Worker nodes are added only when a specific task needs a second machine — not on a fixed timeline. |
| FR-WORK-2 | P1 | Hermes runs as a registered ADT worker, not as the Coordinator/brain. It is the capability provider for: messaging gateway, Kanban operations, sandboxed code execution (its 7 terminal backends), and skill authorship — registered, routed to, and audited exactly like any other worker. |
| FR-WORK-3 | P0 | ADT's onboarding protocol (prove each claimed capability with sealed evidence before a human approves adding a node to the roster) applies to a Hermes worker exactly as it would to any other candidate node. |

### 5.10 Learning & Self-Improvement

| ID | Priority | Requirement |
|---|---|---|
| FR-LEARN-1 | P1 | **In-session capture**: a `skill_manage`-equivalent capability writes or updates a Job note when a non-trivial workflow succeeds or a documented failure is finally solved, scoped to the mode it happened in and gated by that mode's own existing approval policy (no new gate type). |
| FR-LEARN-2 | P1 | **Offline consolidation**: on a schedule, review accumulated Job notes and ADT's evidence-bundle history for patterns; propose a concrete revision through ADT's existing plan-review gate — never a direct commit. Implementation adopts the Executor/Analyst/Mutator loop from `self-improving-agent-skills`: run against test scenarios and score, diagnose failures into a named strategy, apply exactly one surgical change per round, keep if the score improves, revert if it doesn't. |
| FR-LEARN-3 | P2 | **Reflexive self-healing**: point ADT's guaranteed-reversal and heartbeat/health-check patterns at the Coordinator's own infrastructure (a stuck worker, a hung voice pipeline, a wedged event bus), repaired through the same mutation-governance path a client's stuck service would get. Never silently reports a failure as fine. |
| FR-LEARN-4 | P0 (rule) | A learned procedure or proposed revision can change what's *possible*; it can never change what's *allowed* without a human yes. This rule is non-negotiable and applies identically across FR-LEARN-1 through 3. |

## 6. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-1 | **Licensing.** Before any AGPL-licensed source (backtalk, barehands, fullstack-agent) is combined into a single running service, confirm whether AGPL's network-service source-availability clause extends to the combined project. Resolve before this goes from a personal build to anything another person would run. Also confirm ADT's own `LICENSE` file directly (not stated in the shared README) and jarvis_ai's stated MIT terms. |
| NFR-2 | **Data isolation.** MSP client data and personal/financial data are different trust domains and must never share a retrieval context, a credential pool, or an OAuth token pool by default — verify explicitly at every mode boundary, not just at first setup (see FR-MODE-7). |
| NFR-3 | **Copy-and-adapt, not import.** None of the six source projects is a library meant to be pulled in wholesale. Lift specific mechanisms (signal-bus contract, capability manifest, plan-review gate); keep some pieces running as separate services talking over the bus rather than merging code outright. |
| NFR-4 | **Trust posture per environment.** ADT's least-privilege-by-environment principle governs how much governance (approval gates, containment reversal, audit) is active per deployment — the machinery stays present everywhere; only the *approval threshold* is dialed per environment, never removed. |
| NFR-5 | **Existing infrastructure is a candidate, not an assumption.** RM-DATACENTER's Discord approval bot, three-tier Ollama→OpenRouter→Anthropic model routing, and Headscale mesh must be verified as currently live and shaped as described before this design reuses any of them. |
| NFR-6 | **Database.** ADT's coordination schema (tasks, leases, audit) is written and tested against PostgreSQL; local Postgres or SQLite is the default path. The Rainmaker SQL Server is a line-of-business data source MSP/Financial capabilities query, not a replacement for the tested coordination schema. |

## 7. Requirement → Source Traceability

| Requirement area | Primary source mechanism |
|---|---|
| Mode manifest & discovery | ai-memory-vault Phase 3 Discovery + Jobs concept |
| Coordinator, planning, all gates | Agentic Distributed Teams, largely as-is |
| Memory (vault) | ai-memory-vault |
| Memory (ledger) | ADT Postgres + evidence bundles |
| Voice loop | backtalk |
| HUD / command center | jarvis_ai |
| Face plugins / theme packs | ai-visualizer |
| Spatial (interim) | barehands |
| Spatial (target) | hololens-jarvis (kalbry, separate project) |
| Messaging gateway, Kanban, Bot Mode, terminal backends, `execute_code`, `skill_manage`, self-evolution | Hermes Agent (NousResearch) |
| Lazy capability router, converter pipeline, seed specialist catalog | msitarzewski/agency-agents |
| Voice confirmation, offline-optimization mechanics, model-team budgeting, dry-run-by-default | Shubhamsaboo/awesome-llm-apps |

## 8. Open Decisions & Risks

Carried in full detail in [`decisions.md`](decisions.md). Summary:

1. AGPL exposure once AGPL-licensed pieces run inside one combined service (NFR-1).
2. One identity (persona always on the Coordinator machine) vs. genuinely separate personas per machine — the former is the much smaller lift and is assumed unless a reason emerges to change it.
3. Verify MSP-in-a-Box infrastructure (NFR-5) before any capability assumes it.
4. Postgres vs. the Rainmaker SQL Server (NFR-6) — decide when a real MSP-mode capability first needs client/asset data.
5. Hermes: worker, never brain — settled (see FR-WORK-2), documented here so it isn't re-litigated mid-build.

## 9. Phased Delivery Plan

Ordered by what each step needs to already exist, not by calendar time. Matches the discussion document's sequencing exactly; repeated here so the PRD is self-contained.

1. Coordinator on one machine only — local Postgres/SQLite, no Tailscale — planner, capability registry, and approval gate working end to end on a couple of real capabilities.
2. First two modes as manifest + partition + policy bundles: Personal and MSP, chosen specifically because they sit furthest apart on the risk spectrum.
3. Attach ai-memory-vault, partitioned by mode from the start.
4. Bring over jarvis_ai's HUD, repointed at the Coordinator, with a visible current-mode indicator from v1.
5. Add remaining modes (Financial, Day-Job, Revenue Research) once the Personal/MSP boundary has held up in real use.
6. Bring in ai-visualizer's face-plugin system; build the Jarvis theme pack, then a second, before assuming the contract generalizes.
7. Decide Postgres vs. Rainmaker SQL Server once a real MSP capability needs client/asset data.
8. Add a second machine to Tailscale and walk ADT's enrollment path only once a specific MSP task would genuinely benefit from it.
9. Barehands and the formal plugin manifest (beyond mode) — both generalize better with real content to generalize from.
10. Wire in learning last, in order: in-session capture first, offline consolidation once there's real execution history, reflexive self-healing once heartbeat/health-check infrastructure is running.
11. HoloLens integration for the Spatial monitor, once the event bus and Monitor B are real and stable.

## Appendix: Glossary

- **Mode** — a manifest scoping capability, data, and approval policy to one hat the operator wears (see §5.1).
- **Capability** — a registered, plannable action the Coordinator can ground a plan against.
- **Coordinator** — the single process owning planning and every approval gate (ADT-derived).
- **Worker** — a capability-providing node the Coordinator can dispatch to; Hermes runs here.
- **Skin/theme** — a cosmetic bundle (face, palette, voice lines); never touches gate logic.
- **Evidence bundle** — ADT's signed record of a completed run, used for audit and for learning consolidation.
