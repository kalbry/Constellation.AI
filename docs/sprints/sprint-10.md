# Sprint 10 — Model Routing & Capability Spine

**Status:** Not started
**PRD phase:** cross-cutting (plugin spine + §5.8); positioned here because it needs real capabilities, modes, and a worker to route across
**Requirements:** FR-LLM-1, FR-LLM-2, FR-LLM-3, FR-CAP-2, FR-CAP-3, FR-CAP-5 (for types with two examples)
**Prerequisites:** Sprint 9 exit criteria (reputation needs worker plumbing; the lazy router wants a populated registry). FR-LLM-1/2 subtasks only need Sprint 1 and can be pulled earlier if model needs bite sooner — note the pull in STATUS.md.

## Goal

The plugin spine's remaining first-class types get real: **model-provider** becomes a plugin (Claude, local Ollama, future providers interchangeable per persona/task/privacy tier), privacy-tiered routing enforces least-privilege-by-environment, model reputation tracking extends ADT's worker mechanism, MCP becomes the capability wire format, and the registry stops being bulk-loaded into planning context.

## Tasks

### T10.1 — Model-provider plugin type (FR-LLM-1)
- Generalize ADT's swappable `PlannerBrain` + Ollama specialist routing into a provider plugin: a manifest (id, endpoints, capabilities, **egress class**: local-only vs external) and an adapter interface. Ship two providers: one external (e.g. Claude) and one local (Ollama) — the two real examples FR-CAP-5 requires for this type.
- Selection is configurable per persona, per task class, and per privacy tier.

### T10.2 — Privacy-tier routing (FR-LLM-2, NFR-4)
- Classify contexts: anything touching production systems or secrets routes only to `egress: local` providers; everyday drafting may use any configured provider. Tier derives from mode + capability tags (e.g. any capability tagged into MSP client work or credential-touching classes ⇒ local-only).
- Enforced in the routing layer, fail-closed: if no local provider is available for a local-only task, the task waits/fails — it never silently upgrades to an external provider. Tested with a canary secret in context.

### T10.3 — Model reputation (FR-LLM-3)
- Extend ADT's per-worker reputation records to models: after a run, record whether the model's output held up (gate approvals, reversals, downstream failure, operator correction as signals). Surface per-model stats; routing may prefer reputation within a tier but never crosses a privacy tier for reputation reasons.

### T10.4 — MCP as capability wire format (FR-CAP-2)
- Adopt MCP for the capability plugin type: registering a third-party capability = pointing at an MCP server + assigning tags/mode membership + gate classification. Wrap one real external integration as the proof. Sprint 9's per-MCP-server mode enablement (manifest `capabilityScope.mcpServers`) now applies to Coordinator-side capabilities too.
- Every MCP-sourced action still flows through grounding and ADT's gates — MCP is transport, not trust.

### T10.5 — Lazy capability router (FR-CAP-3)
- Adapt agency-agents' lazy-router pattern: `search` / `inspect` / `load` / `delegate` as the fixed interface over the on-disk registry catalog. The planner grounds against search/inspect results, loading full capability definitions only when a plan commits to them — never bulk-loading the registry into context. Measure planning-context size before/after with the five-mode registry.

### T10.6 — Plugin-spine specs (FR-CAP-5)
- Types with two real examples now: **mode** (five), **face/theme** (two, per Sprint 8), **model-provider** (two, per T10.1). Write their formal specs under `docs/plugins/`. Capability-as-MCP gets specified once a second MCP-wrapped capability exists; note the trigger in the backlog.

## Exit criteria

1. Same task runs against Claude and Ollama by config flip; provider manifests validate.
2. Privacy-tier canary test: a secret-bearing context routed while only an external provider is up ⇒ refusal, not silent egress. In the ledger, every run records which provider served it and its tier.
3. Reputation records accumulate per model and are visible; tier boundary never crossed by preference, tested.
4. One real third-party capability registered purely by MCP pointer, planned, gated, executed.
5. Lazy-router in place; planner context no longer contains the full registry (measured, numbers in STATUS.md).
6. `docs/plugins/` specs committed for mode, face, theme, model-provider. STATUS.md updated.

## Out of scope

Multi-model advisor/orchestrator/worker teams (FR-LLM-4 — backlog), seed catalogs (FR-CAP-4 — backlog), and any pre-existing model-routing infrastructure from the operator profile unless Sprint 0 verified it live (then it's a provider plugin candidate, noted only).

## Handoff notes for the next agent

Sprint 11's consolidation loop should record model reputation signals too — point at where reputation write hooks live. If T10.5 changed how grounding assembles context, re-run Sprint 2/7's grounding-refusal tests and say so.
