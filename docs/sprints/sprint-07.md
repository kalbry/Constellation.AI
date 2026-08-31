# Sprint 7 — Remaining Modes & Boundary Hardening

**Status:** Not started
**PRD phase:** 5 ("Add remaining modes once the Personal/MSP boundary has held up in real use")
**Requirements:** FR-MODE-5 (exercised for real), FR-MODE-6, NFR-2
**Prerequisites:** Sprints 3, 4 exit criteria, **plus** a real-use soak: the operator has actually used Personal and MSP modes day-to-day and the boundary has held. Do not start this sprint straight after Sprint 4 lands — the PRD's phase 5 gate is real use, not test suites.

## Goal

The operator's remaining three hats — Financial, Day-Job Coordinator, Revenue Research — become modes, created through Sprint 3's discovery flow (not hand-authored), and the mode boundary gets its standing verification so NFR-2 is continuously enforced rather than setup-time-only.

## Tasks

### T7.1 — Soak review (entry gate)
- Before creating anything: review the ledger for the soak period. Any cross-mode leak, wrong-mode grounding, or gate misfire found in real use becomes a fix task **in this sprint, before new modes are added**. Record findings in STATUS.md even if clean.

### T7.2 — Create the three modes via discovery (FR-MODE-5)
- Run `add a mode` three times with the operator: Financial, Day-Job, Revenue Research. This doubles as the first real exercise of Sprint 3's standing command by its actual user; capture friction notes.
- Financial mode is a second high-trust domain (money adjacent): expect `confirm`+`alwaysApprove` posture with `money-movement`-class tags always gated. Day-Job and Revenue Research land wherever discovery honestly puts them.
- Each new mode: distinct vault partition, distinct `credentialPoolId`, `walledOffFrom` listing all four others (unless the operator explicitly chooses a cross-link — record it in decisions.md if so).
- Register the minimum real capabilities each mode needs to be useful (even read-only). "Wanted but unavailable" lists from discovery feed the backlog.

### T7.3 — Standing boundary verification (NFR-2: "verify explicitly at every mode boundary, not just at first setup")
- A boundary check that runs on every mode switch (and on demand): asserts the incoming mode's context contains only its partition, its credential pool resolves to its own pool id, and no other mode's canary is retrievable. Failures block the switch and emit a loud event.
- Add canary notes to every partition as fixtures for this check.

### T7.4 — Five-mode scale pass
- With five modes live: mode listing UX, badge legibility, priming cost per mode, event-stream volume. Fix anything that degraded; note measurements for Sprint 10's routing decisions.

## Exit criteria

1. Soak review recorded; any found boundary issue fixed with a regression test.
2. All five modes exist, discovery-created (manifests' `createdVia` proves it), valid, and demonstrably useful for at least one real task each (ledger evidence).
3. Pairwise wall tests pass across all five modes (generate the pairs, don't hand-write ten tests).
4. Boundary verification runs on every switch; a deliberately planted violation blocks the switch, tested.
5. Distinct credential pools for all five, fail-closed still holding. STATUS.md updated; **M2 (Usable daily) declared** once Sprint 6 is also done (Sprint 8 recommended but not required for M2).

## Out of scope

Seed capability catalogs from agency-agents (FR-CAP-4, backlog), Rainmaker SQL Server decision (decisions.md says decide when an MSP capability first needs client/asset data — if T7.2 hits that moment, record the decision, but don't force it).

## Handoff notes for the next agent

This sprint is unusually operator-heavy (soak, interviews, real tasks) — an AI agent picking it up should prepare the checklists and fixtures, then explicitly hand the interactive parts to the owner via STATUS.md rather than simulating answers. If the Rainmaker decision point arrived, make sure decisions.md moved it to Settled with the reasoning.
