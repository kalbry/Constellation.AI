# Build Status

> Single source of truth for where the build is **right now**. Read this second (after `/CLAUDE.md`), before any work. Update it at the end of every session per the [handoff protocol](README.md).

**Last updated:** 2026-08-31
**Working branch:** `claude/build-plan-sprints-t4kp13` (planning docs; implementation sprints may move to a long-lived branch — record the change here when it happens)

## Dashboard

| Field | Value |
|---|---|
| Phase | Pre-implementation — planning docs complete, no application code |
| Active sprint | **Sprint 0 — Groundwork & Verification** ([brief](../sprints/sprint-00.md)) — not started |
| Milestones | M1 ☐ · M2 ☐ · M3 ☐ |
| Build/tests | n/a — no code yet |

### Sprint progress

| Sprint | Status |
|---|---|
| 0 — Groundwork & verification | Not started |
| 1 — Coordinator core | Blocked on S0 |
| 2 — Mode system v1 | Blocked on S1 |
| 3–11 | See [build-plan.md](../build-plan.md) §3 |

### In flight (claimed work)

*(none — claim tasks here before starting them)*

### Blockers — owner action needed

- **S0/T0.1 + T0.2 access:** the license audit and MSP-in-a-Box verification need access to the source repos and RM-DATACENTER infrastructure. An agent should attempt the public-repo license reads first and hand the owner only what it genuinely can't reach.

### Open questions (mirror of decisions.md Open items)

1. AGPL exposure + ADT license verification (blocks combining AGPL code; blocks any distribution)
2. MSP-in-a-Box infra still live/shaped as described?
3. Postgres vs Rainmaker SQL Server (decide at first MSP client-data capability — likely S7)
4. Coordinator event schema — to be settled in S0/T0.3

## Session log

*(newest first; entries follow [HANDOFF-TEMPLATE.md](HANDOFF-TEMPLATE.md))*

### 2026-08-31 — Claude (planning session) — pre-sprint

**Worked on:** Repo review; creation of the build plan, sprint briefs 0–11, backlog, handoff protocol, CLAUDE.md; moved PRD/decisions/schema into `docs/` to match the README's links.
**Result:** Planning layer complete. The repo now contains everything an agent needs to pick up Sprint 0 cold.
**Deviations from the brief:** n/a (no sprint active).
**Decisions touched:** none — all existing Open items remain open, assigned to Sprint 0.
**Blockers:** none for starting Sprint 0 (see owner-access note above for two of its tasks).
**Next action (imperative, for a stranger):** Read `/CLAUDE.md`, then open [`docs/sprints/sprint-00.md`](../sprints/sprint-00.md) and begin with T0.1 (license audit — the public source repos are readable without owner access) and T0.3 (event schema v0). Claim them under "In flight" first.
**Warnings / context:** The PRD is the requirements authority; the build plan is the sequencing authority; decisions.md Settled items are not to be re-litigated (notably: Hermes is a worker, never the brain).
