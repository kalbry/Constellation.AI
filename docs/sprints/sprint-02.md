# Sprint 2 — Mode System v1 (Personal + MSP)

**Status:** Not started
**PRD phase:** 2 ("First two modes as manifest + partition + policy bundles")
**Requirements:** FR-MODE-1, FR-MODE-2, FR-MODE-6, FR-GOV-2 (mode-scoping half), FR-GOV-3 (policy application), NFR-2
**Prerequisites:** Sprint 1 exit criteria.

## Goal

Modes become real: two hand-authored manifests (Personal and MSP — deliberately the furthest apart on the risk spectrum, per PRD phase 2), loaded and enforced by the Coordinator. Switching modes changes what the planner can ground against, what data is in context, and when gates fire — and changes nothing about how the gate itself works.

Discovery/interview flow is **Sprint 3**; here the manifests are written by hand against the existing schema.

## Tasks

### T2.1 — Manifest loader (FR-MODE-1, FR-MODE-2)
- Load and validate mode manifests against [`docs/mode-manifest.schema.json`](../mode-manifest.schema.json). Reject anything invalid with a precise error.
- Storage form honors FR-MODE-2: the manifest is structured frontmatter on an ai-memory-vault-style Job note (markdown body free-form). The vault itself attaches in Sprint 4; until then notes live under `modes/` in the repo layout with the same file shape, so Sprint 4 is a relocation, not a rewrite.

### T2.2 — Author the two manifests
- `personal` (domain: personal) and `msp-sysadmin` (domain: work — the schema's own example is the starting point). Real capability tags from the Sprint 1 registry; add one or two MSP-flavored capabilities (even read-only stubs) so the two modes genuinely differ in scope.
- Each lists the other in `walledOffFrom`; each has a distinct `credentialPoolId`.
- Approval postures deliberately different: `personal` → `freely` or `confirm`, `msp-sysadmin` → `confirm` with `alwaysApprove` exceptions, so switching modes observably changes gating.

### T2.3 — Mode-scoped grounding (FR-GOV-2)
- Populate the mode-membership field Sprint 1 left on capability tags. The planner grounds only against capabilities in the active mode's `capabilityScope.tags`. A capability outside the active mode is exactly as unplannable as an unregistered one — same refusal path, tested.

### T2.4 — Approval policy application (FR-GOV-3)
- The active mode's `approvalPolicy` sets when gates fire: `freely` / `confirm` / `always-approve`, plus `alwaysApprove` exceptions that only ever tighten. Test the tightening invariant: an exception can never make something *less* gated than the default.
- The gate mechanism (digest binding, before/after check, containment reversal) is untouched by mode. Add a test asserting the gate code path is identical across modes — only the fire/skip decision differs.

### T2.5 — Data partition wall (FR-MODE-6, NFR-2)
- Implement partition isolation structurally: per-mode data roots (directories now, vault partitions in Sprint 4) and per-mode context assembly. The Coordinator's context builder can physically only see the active mode's partition — pass the partition root in, never filter a global view.
- Credential pools resolve by the manifest's `credentialPoolId` only. There is no default/shared pool; a capability requesting credentials in a mode with no pool configured fails closed. Tested.

### T2.6 — Mode switching
- A `mode switch <id>` operation: flips active mode, rebuilds context from the new partition, emits `mode.switched` on the event stream. Nothing from the previous mode's context survives the switch — write the test that proves a fact placed in Personal's partition is unreachable in MSP mode and vice versa.

## Exit criteria

1. Both manifests validate, load, and appear in a `modes list` operation.
2. Cross-mode grounding refusal tested: a capability only in `msp-sysadmin` cannot be planned in `personal`, and vice versa.
3. Same action, different modes, different gating — demonstrated and tested (freely vs. confirm on the shared read capability, per the manifests' postures).
4. Partition wall test: data written in one mode's partition is unreachable — not merely unreturned — in the other. Credential fail-closed test passes.
5. Tightening-only invariant on `alwaysApprove` tested.
6. `mode.switched` and mode-id-stamped events validate against the schema. STATUS.md updated; **M1 (Governed core) declared** if all above hold.

## Out of scope

Discovery questions, remaining three modes, vault attach, Hermes profile mapping (FR-MODE-7's Hermes half — Sprint 9), any UI.

## Handoff notes for the next agent

After this sprint, S3 (discovery), S4 (vault), and S5 (HUD) are all unblocked and independent — check STATUS.md for which is prioritized. If you touched the manifest schema at all, version it and note the change; Sprint 3's interview writes manifests against it and Sprint 4 relocates the notes it stores.
