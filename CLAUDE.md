# CLAUDE.md — Agent Onboarding

Constellation is a single modular agent harness: one Coordinator, one memory system, one capability registry, switched between "hats" by **mode**. It is being built for one operator (Bryan / kalbry) by many agent sessions. You are one of those sessions.

## Read in this order, every session

1. This file.
2. [`docs/handoff/STATUS.md`](docs/handoff/STATUS.md) — where the build is right now, what's claimed, what's blocked. **The active sprint named there is your scope.**
3. The active sprint brief in [`docs/sprints/`](docs/sprints/).
4. [`docs/decisions.md`](docs/decisions.md) — before proposing anything architectural.

Full pick-up/handoff contract: [`docs/handoff/README.md`](docs/handoff/README.md). It is mandatory — including the session-end checklist, even for tiny or failed sessions.

## Document map

| Document | Authority over |
|---|---|
| [`docs/PRD.md`](docs/PRD.md) | Requirements — what must exist (FR/NFR ids). Wins all requirement disputes. |
| [`docs/build-plan.md`](docs/build-plan.md) | Sequencing, sprint list, Definition of Done, risks. Wins ordering disputes. |
| [`docs/sprints/sprint-NN.md`](docs/sprints/) | The active work package: tasks, exit criteria, handoff notes. Living documents. |
| [`docs/decisions.md`](docs/decisions.md) | Settled calls (do not re-litigate) and Open items (do not guess — resolve or escalate). |
| [`docs/backlog.md`](docs/backlog.md) | Deferred work + the trigger that activates each item. |
| [`docs/operator-profile.md`](docs/operator-profile.md) | Everything deployment-specific (this operator's modes, infrastructure, data sources). The plan/sprints stay generic and reference this; an adopter swaps this one file. Never hardcode operator facts into the plan. |
| [`docs/mode-manifest.schema.json`](docs/mode-manifest.schema.json) | The mode manifest shape. |
| [`docs/handoff/`](docs/handoff/) | STATUS.md (live state), protocol, session template. |

## Hard rules (from the PRD/decisions — not yours to trade off)

1. **One gate, always ADT's.** Exactly one approval mechanism, owned by the Coordinator. Skins, modes, models, and learned procedures may change when a gate fires or how it's worded — never whether the mechanism exists or how it works. Any change touching gate code paths ships with tests in the same commit.
2. **Hermes is a worker, never the brain.** Settled. Don't re-open it.
3. **Mode data walls are structural.** Partition isolation (separate folders/pools), never post-hoc filtering. MSP client data and personal/financial data never share a retrieval context, credential pool, or OAuth pool.
4. **Learned things change what's possible, never what's allowed** without a human yes (FR-LEARN-4).
5. **Copy-and-adapt, not import** (NFR-3). Lift named mechanisms from the source repos with a header comment citing the source; never vendor a repo wholesale. Mind the licenses (`docs/licenses.md` once Sprint 0 lands; backtalk/barehands/fullstack-agent are AGPL).
6. **Single machine until a sprint brief says otherwise.** No Tailscale, no NATS, no worker fleet — the seams exist; the infrastructure stays uninstalled.
7. **Don't simulate the owner.** Interviews, approvals, credentials, infra checks that need their access: prepare the materials, then record an owner-action item in STATUS.md.

## Conventions

- **Branch:** whatever STATUS.md names. Commit prefix = sprint id (`S3: add axis-question persistence`). Push everything before the session ends — this may be an ephemeral environment.
- **Traceability:** every task cites FR/NFR ids; every exit criterion is checked only with its named proof.
- **Scratch work** goes to your session scratchpad, never into the repo.
- **No model identifiers** in commits, PRs, or code comments.

## Current state

Pre-implementation: docs only, no application code. First implementation work is [Sprint 0](docs/sprints/sprint-00.md). Check STATUS.md — it supersedes this paragraph.
