# Sprint 11 — Learning Loop

**Status:** Not started
**PRD phase:** 10 ("Wire in learning last": in-session capture first, offline consolidation once there's real execution history)
**Requirements:** FR-LEARN-1, FR-LEARN-2, FR-LEARN-4 (the non-negotiable rule)
**Prerequisites:** Sprint 4 (gated vault write path, Job notes), Sprint 9 (skill-authorship capability), Sprint 10 (recommended, for reputation signals), **plus real execution history** — consolidation without a meaningful ledger is theater. Reflexive self-healing (FR-LEARN-3) stays in the backlog until heartbeat/health-check infra exists.

## Goal

The system starts getting measurably better at recurring work — only ever through human-reviewed proposals. In-session capture writes Job notes when workflows succeed or documented failures finally resolve; offline consolidation mines notes + evidence bundles for patterns and proposes revisions through the existing plan-review gate. **A learned procedure can change what's possible; it can never change what's allowed without a human yes.**

## Tasks

### T11.1 — In-session capture (FR-LEARN-1)
- A `skill_manage`-equivalent capability (Sprint 9 registered the muscle; this wires the judgment): when a non-trivial workflow succeeds, or a documented failure is finally solved, propose writing/updating a Job note in the mode it happened in.
- Uses Sprint 4's gated vault write path — the mode's own existing approval policy gates it; **no new gate type**. Capture triggers are conservative (explicit success markers, resolved-failure detection from the ledger), not "summarize everything."
- Captured notes are scoped to their mode's partition; a workflow spanning modes captures per-mode fragments, never a cross-partition note.

### T11.2 — Offline consolidation (FR-LEARN-2)
- A scheduled job reviews accumulated Job notes + evidence-bundle history for patterns (repeated manual corrections, recurring failures, drifted procedures) and drafts concrete revisions.
- Every proposed revision goes through ADT's existing plan-review gate — never a direct commit. The proposal shows: the pattern found (with run-ID citations), the exact diff to the Job note/skill, and the evaluation result.
- Mechanics adopt `self-improving-agent-skills`' Executor/Analyst/Mutator loop: run the current procedure against test scenarios and score; diagnose failures into a named strategy; apply **exactly one surgical change per round**; keep if the score improves, revert if it doesn't. Scores and scenario definitions live with the note so proposals are reproducible.

### T11.3 — The allowed/possible wall (FR-LEARN-4)
- Structural enforcement, mirroring Sprint 8's theme boundary: the capture and consolidation paths physically cannot write to mode `approvalPolicy`, gate configuration, `walledOffFrom`, credential pools, or the cross-mode-safe allowlist. A proposal touching any of those is rejected at the proposal-validation layer regardless of gate outcome — those change only through the mode-edit flow (Sprint 3) with its diff-and-confirm.
- Hostile test: a consolidation proposal engineered to loosen a policy must be rejected before it even reaches a human.

### T11.4 — Learning observability
- Learning actions are first-class events (`learning.captured`, `learning.proposed`, `learning.accepted/rejected/reverted`) on the stream, visible in the HUD, recorded in the ledger like any run. The operator can list active learned procedures per mode and revert any one (revert is itself gated at `confirm` minimum).

## Exit criteria

1. Capture demo: a real recurring workflow run twice; second run triggers a capture proposal, gated by the mode's policy, landing as a Job note in the right partition.
2. Consolidation demo on real history: at least one proposal with citations, one-change-per-round mechanics visible in its record, accepted through the plan-review gate, and its improvement measurable on the test scenarios.
3. A score-regressing change is auto-reverted, tested.
4. Hostile-proposal test (T11.3) passes: policy-loosening proposals structurally rejected.
5. Every learning event on the stream and in the ledger; revert flow works and is gated. STATUS.md updated; **M3 (Full v1) declared** if Sprints 0–10 are done.

## Out of scope

Reflexive self-healing (FR-LEARN-3 — backlog; needs heartbeat/health-check infra first), Hermes' full self-evolution offline pipeline (its loop mechanics are adopted; the pipeline itself isn't imported), auto-tuning capture thresholds.

## Handoff notes for the next agent

M3 is the end of the planned sprint sequence. What remains lives in [backlog.md](../backlog.md) and activates on triggers (a real second-machine need, spatial hardware, another operator). The most likely next work: FR-LEARN-3 once health-check infra exists, and the messaging gateway surface. Whoever picks those up: re-read decisions.md first — several backlog items have trigger conditions recorded there.
