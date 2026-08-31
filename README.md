# Constellation.AI

One modular agent harness, several hats. Combines a memory/voice/face stack, a governed multi-agent coordination fabric, a Hermes-backed capability worker, and a reskinnable presence layer (Jarvis, Batcomputer, Ultron, HAL) into a single Coordinator that switches by **mode** rather than running separate agents per job.

## Requirements

- **[docs/PRD.md](docs/PRD.md)** — the build spec: goals, functional requirements by layer, non-functional requirements, and a phased delivery plan.
- **[docs/decisions.md](docs/decisions.md)** — settled calls and open questions, kept separate from the PRD so they don't get re-litigated mid-build.
- **[docs/mode-manifest.schema.json](docs/mode-manifest.schema.json)** — the JSON shape a mode's manifest (an enriched ai-memory-vault Job note) satisfies.

## Execution

- **[docs/build-plan.md](docs/build-plan.md)** — the execution plan: sprint sequence, dependency graph, milestones, Definition of Done, risk register.
- **[docs/sprints/](docs/sprints/)** — one self-contained brief per sprint (goal, tasks, exit criteria, handoff notes), Sprint 0 through Sprint 11.
- **[docs/backlog.md](docs/backlog.md)** — deferred work, each item with the trigger that activates it.
- **[docs/operator-profile.md](docs/operator-profile.md)** — the one deployment-specific file (this operator's modes, pre-existing infrastructure, data sources). The plan stays generic; an adopter replaces this file with their own.

## Working on this repo

- **[CLAUDE.md](CLAUDE.md)** — agent onboarding: document map, hard rules, conventions. Read first.
- **[docs/handoff/STATUS.md](docs/handoff/STATUS.md)** — live build state: active sprint, blockers, session log. Read second.
- **[docs/handoff/README.md](docs/handoff/README.md)** — the mandatory pick-up/handoff protocol between agent sessions.

Status: **pre-implementation.** These documents are the output of an architecture discussion across six source projects (see PRD §3) plus the derived build plan; no application code exists in this repo yet. First implementation work is [Sprint 0](docs/sprints/sprint-00.md).
