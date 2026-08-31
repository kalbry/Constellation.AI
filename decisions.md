# Decisions Log

Open questions and settled calls from the architecture discussion, kept here so they don't get re-litigated mid-build. "Settled" means a direction was chosen and reasoned through, not that it's been implemented or verified.

## Settled

### Hermes: worker, never brain
jarvis_ai's HUD swaps its Hermes Sessions-API/SSE dependency for the Coordinator's own event stream early — running both as parallel brains and reconciling them later was rejected outright. Separately, Hermes' feature set (messaging gateway, Kanban, sandboxed execution, skill authorship) is real enough that leaving it out entirely wastes working code. Resolution: Hermes runs as a registered ADT worker for those specific features. ADT keeps planning, grounding, and every gate. Hermes' own approval prompts and DM pairing are forced off wherever ADT's gate already covers the same action — exactly one gate governs a given action, and it's always ADT's.

### Mode manifests are generic, not a five-item menu
The first pass at modes (Personal/Financial/MSP/Day-Job/Revenue-Research) was specific to one operator's situation and wouldn't generalize. Resolution: a mode is a five-field manifest (identity, capability scope, data scope, approval policy, optional persona overrides) produced by open discovery questions, never offered as a pick-list. See PRD §5.1.

### Deployment shape and domain scope are asked before mode discovery
Two axis questions settle the container mode-discovery runs inside: stay local vs. leave room for distribution (reserves a machine-identity slot, installs nothing), and personal/work/creative/mix (fixed, coarse, always-separate buckets, mirroring ai-memory-vault's own always-separate "Personal" folder). See PRD §5.1, FR-MODE-4.

### One identity, not many
The persona ("your agent," the thing with a name/voice/face) lives on the Coordinator machine; every other machine is strictly a worker it delegates to. This keeps the vault and persona centralized and matches what ADT's own design already assumes. Revisit only if a concrete reason for genuinely separate per-machine personas emerges — none has so far.

### Distributed infrastructure is scaffolded, not activated, by default
"Leave room for it" in the deployment-shape question reserves an inert machine-identity slot and tags capabilities with locality metadata. It does not install Tailscale or NATS. Those turn on only when a specific task needs a second machine.

## Open — needs a decision or verification before it blocks a build step

### AGPL exposure
backtalk, barehands, and fullstack-agent itself ship AGPL-3.0-or-later; ai-memory-vault ships CC BY-SA 4.0; jarvis_ai ships MIT; ADT's own `LICENSE` file was never confirmed directly (only its README was shared). If AGPL-licensed code ends up inside one combined network service, AGPL's source-availability terms likely extend to the whole. **Action:** read ADT's actual `LICENSE` file, and get a real answer on AGPL exposure, before this goes from a personal build to anything another person would run.

### Verify MSP-in-a-Box infrastructure before reusing it
RM-DATACENTER's Discord approval bot, the three-tier Ollama → OpenRouter → Anthropic model routing, and Headscale as a mesh are things that were already built — but "already exists" needs confirming as still-live and still-shaped-that-way, not assumed. **Action:** check each of the three against current state before any capability in this build points at them.

### Postgres vs. the Rainmaker SQL Server
ADT's coordination schema (tasks, leases, audit) is written and tested against PostgreSQL — that's the lower-risk path for the ledger itself. The SQL Server reads better as a line-of-business source MSP/Financial capabilities query (client records, billing) than as a ledger replacement. **Action:** decide when a real MSP-mode capability first needs client or asset data, not before. Adding that box to Tailscale can happen on its own timeline regardless.

### Retiring Hermes as jarvis_ai's brain — implementation detail
Settled in direction (see above); not yet worked out mechanically how the HUD's event-feed contract changes shape when it points at ADT's Coordinator instead of Hermes' SSE stream. **Action:** define that event schema as part of Phase 1 of the delivery plan.

## Design principle, not a decision — repeated because it's load-bearing

A skin, mode, or learned procedure can change **policy** (how cautious, what's worded how) or **presentation** (palette, voice, layout). None of them can ever change the underlying **mechanism** — the approval gate and audit trail stay fixed in the Coordinator regardless of skin, mode, model, or self-authored capability. Every decision above was made to keep this true, not around it.
