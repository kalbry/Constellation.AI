# Operator Profile

**This file is the only place deployment-specific facts live.** The build plan, sprint briefs, and backlog are written generically and reference this profile wherever they need a concrete mode, machine, or piece of pre-existing infrastructure. Another adopter of Constellation replaces this one file with their own; the plan itself should need no edits.

If a sprint brief or the build plan ever names something operator-specific directly, that's a layering bug — move the fact here and repoint the reference.

**Current operator:** Bryan (kalbry) · **Last updated:** 2026-08-31

## Deployment shape

- Single machine today; "leave room for distribution" is the expected answer to the Sprint 3 deployment-shape axis question (inert machine-identity slot, nothing distributed installed). Confirmed only when the axis question is actually asked and persisted.

## Expected modes (the "five hats")

These are the modes discovery is *expected* to produce for this operator — they are context for sprint sizing, never a menu presented to the user (FR-MODE-3 forbids that):

| Expected mode | Domain | Risk posture expectation | Arrives |
|---|---|---|---|
| Personal secretary | personal | low — `freely`/`confirm` | Sprint 2 |
| MSP sysadmin | work | high — `confirm` + `alwaysApprove` on production changes | Sprint 2 |
| Financial planner | personal/work | high — money-movement always gated | Sprint 7 |
| Day-job coordinator | work | medium | Sprint 7 |
| Revenue-stream researcher | work/creative | low-medium | Sprint 7 |

Sprint 2 hand-authors the first two (chosen as the furthest-apart risk pair); Sprint 7 creates whatever the operator's *actual* remaining hats are via discovery — if real life has drifted from this table, discovery wins and this table gets corrected.

## Pre-existing infrastructure — candidates for reuse (NFR-5)

Infrastructure this operator already runs that the design *may* reuse. Per NFR-5, each item must be verified as still live and still shaped as described **before** anything in the build points at it (Sprint 0, task T0.2). An adopter with no pre-existing infrastructure leaves this table empty and marks T0.2 n/a.

| Item | Candidate role in Constellation | Verified? |
|---|---|---|
| RM-DATACENTER Discord approval bot | Possible additional approval surface (would still front ADT's gate, never replace it) | ☐ not yet |
| Three-tier Ollama → OpenRouter → Anthropic model routing | Model-provider plugin candidate (Sprint 10) | ☐ not yet |
| Headscale mesh | Mesh candidate if/when a second machine activates (backlog) | ☐ not yet |

Nothing in Sprints 0–9 depends on any of these; verification exists so later work can reuse them safely, or strike them from this table and move on.

## Line-of-business data sources

| Source | Role | Decision trigger |
|---|---|---|
| Rainmaker SQL Server | Data *source* MSP/Financial capabilities may query (client records, billing) — never the coordination ledger (NFR-6) | Decide integration when the first real MSP capability needs client/asset data (likely Sprint 7); record in decisions.md |

## Owner-only work

Structural owner responsibilities the sprints hand back to this operator (see handoff protocol): discovery interviews as the real user, the Sprint 7 real-use soak, credentials/infrastructure access, license-risk acceptance, and every human approval the gates require.
