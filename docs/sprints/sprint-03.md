# Sprint 3 — Mode Discovery Interview

**Status:** Not started
**PRD phase:** 2 (completes the mode system's front door)
**Requirements:** FR-MODE-3, FR-MODE-4, FR-MODE-5
**Prerequisites:** Sprint 2 exit criteria. Can run in parallel with Sprints 4 and 5.

## Goal

Modes stop being hand-authored files: the system conducts the discovery conversation that produces them. Two axis questions first, then open discovery, then a proposed mode breakdown the user confirms before anything is created. The same flow serves initial setup and the standing "add a mode" / "edit mode X" commands forever after.

Source mechanism: ai-memory-vault's Phase 3 Discovery pattern (see `docs/source-map.md`).

## Tasks

### T3.1 — Axis questions (FR-MODE-4)
- Asked once, before any mode discovery, persisted as system-level (not mode-level) config:
  - **Deployment shape** — stay local vs. leave room for distribution. "Leave room" reserves an inert machine-identity slot and turns on locality tagging for capabilities; it installs nothing (decisions.md: "scaffolded, not activated").
  - **Domain scope** — personal / work / creative / a mix. Creates the fixed, always-separate top-level buckets that mode partitions live under.
- Re-running setup must not silently re-answer these; changing them is an explicit, confirmed operation.

### T3.2 — Open discovery flow (FR-MODE-3)
- Adapt ai-memory-vault's discovery interview: open questions ("what fills your time," "what would be risky to get wrong," "who else's data do you touch"), **never** a menu of professions.
- From the answers, the system drafts a proposed mode breakdown: for each proposed mode, a draft manifest (identity, capability scope from registered capabilities, data scope with `walledOffFrom` defaulting to *every* other mode, approval policy inferred from the risk answers, persona overrides only if volunteered).
- The proposal is presented for review; nothing is created until the user confirms. Confirmed manifests go through Sprint 2's loader/validator — the interview has no privileged write path.

### T3.3 — Standing commands (FR-MODE-5)
- `add a mode` and `edit mode <id>` run the same discovery flow (scoped to one mode for edits), available indefinitely, not first-run-only.
- Edits to `dataScope` or `approvalPolicy` on an existing mode always show a before/after diff and require confirmation — these are the two fields where a careless edit breaches NFR-2 or loosens gating.
- Manifest `identity.createdVia` is set honestly (`setup-discovery` vs `standing-command`).

### T3.4 — Guardrails
- The interview can propose but never activate a looser approval posture than the mode's current one without the diff-and-confirm step (mirrors the tightening-only spirit of FR-GOV-3).
- The interview cannot create capabilities or credentials — it only references registered ones, and lists as "wanted but unavailable" anything the user described that has no registered capability (feeds future capability work).

## Exit criteria

1. Fresh-setup walkthrough (scripted or transcript committed under `docs/examples/`): axis questions → discovery → proposal → confirm → two or more valid, loaded manifests.
2. Axis answers persist and are not re-asked; changing deployment shape is explicit and leaves an inert machine slot when "leave room" is chosen (assert nothing distributed got installed).
3. `edit mode` on approval policy shows a diff and requires confirmation, tested.
4. A discovery answer implying an unregistered capability yields a "wanted but unavailable" note, not a phantom tag in the manifest.
5. All interview-produced manifests pass the same schema validation path as hand-authored ones. STATUS.md updated.

## Out of scope

Voice-driven interviews (text is fine until Sprint 6), persona/theme suggestions beyond pass-through, auto-generating the remaining three real modes (that's Sprint 7, using this flow).

## Handoff notes for the next agent

Sprint 7 uses this flow to create Financial, Day-Job, and Revenue Research for real. If the proposal heuristics (risk answers → approval posture) live anywhere non-obvious, point at them in STATUS.md — Sprint 7's operator walkthrough will exercise them hard.
