# Constellation.AI

One modular agent harness, several hats. Combines a memory/voice/face stack, a governed multi-agent coordination fabric, a Hermes-backed capability worker, and a reskinnable presence layer (Jarvis, Batcomputer, Ultron, HAL) into a single Coordinator that switches by **mode** rather than running separate agents per job.

- **[docs/PRD.md](docs/PRD.md)** — the build spec: goals, functional requirements by layer, non-functional requirements, and a phased delivery plan.
- **[docs/decisions.md](docs/decisions.md)** — settled calls and open questions, kept separate from the PRD so they don't get re-litigated mid-build.
- **[docs/mode-manifest.schema.json](docs/mode-manifest.schema.json)** — the JSON shape a mode's manifest (an enriched ai-memory-vault Job note) satisfies.

Status: **pre-implementation.** These documents are the output of an architecture discussion across six source projects (see PRD §3); no application code exists in this repo yet.
