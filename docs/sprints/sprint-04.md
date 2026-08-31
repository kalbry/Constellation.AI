# Sprint 4 — Memory Vault

**Status:** Not started
**PRD phase:** 3 ("Attach ai-memory-vault, partitioned by mode from the start")
**Requirements:** FR-MEM-1, FR-MEM-2, FR-MEM-3
**Prerequisites:** Sprint 2 exit criteria. Can run in parallel with Sprints 3 and 5.

## Goal

The second memory lane arrives: a Personal vault (ai-memory-vault — what the agent *knows*) alongside Sprint 1's ledger (what the agent *did*), kept separate and cross-linkable. The vault is partitioned by mode from its first write; mode Job notes relocate into it.

## Tasks

### T4.1 — Attach ai-memory-vault (FR-MEM-1)
- Adapt (copy-and-adapt, NFR-3; note the CC BY-SA 4.0 license implications recorded in Sprint 0's audit — attribution and share-alike apply to the vault-derived content structures) ai-memory-vault's note store, priming mechanism, and Jobs concept as the Coordinator's knowledge lane.
- The vault is a distinct store from the ledger DB. No table, file tree, or retrieval index is shared between the lanes.

### T4.2 — Partition by mode (FR-MEM-2, FR-MODE-6)
- Vault layout: fixed domain buckets from the axis answers at top level, one partition per mode beneath. Created partitioned; there is never a flat-vault migration step.
- Sprint 2's context builder repoints from `modes/` directories to vault partitions. Mode Job notes (the manifests) move to their home: one master note per mode in its own partition, per FR-MODE-2.
- Re-run Sprint 2's partition-wall tests against the vault: a note in Personal's partition is unreachable in MSP mode, structurally.

### T4.3 — Priming per mode
- ai-memory-vault's priming ("AI Priming" — the context pre-load) assembles only from the active mode's partition plus system-level notes explicitly marked cross-mode-safe (e.g. the operator's name). The cross-mode-safe set is a small, enumerated allowlist, not a tag anyone can apply — adding to it is a gated action.

### T4.4 — Cross-linking, additive only (FR-MEM-3)
- A vault note may cite a ledger run ID (link syntax + resolver that renders the run's summary on demand).
- A completed run's evidence bundle can be *promoted* into a vault daily note — an explicit operation that copies a summary into the run's own mode partition, never an automatic sync, and never a hole in the wall (a Personal-mode note citing an MSP run ID resolves to "not in this mode's scope").

### T4.5 — Vault write path through governance
- Vault writes are capabilities like anything else (`vault.note.write`, mode-scoped, subject to the mode's approval policy). This is the seam Sprint 11's learning capture (FR-LEARN-1) will reuse — it must not get a bespoke ungated write path now.

## Exit criteria

1. Vault attached; mode manifests live as Job notes in their partitions; Sprint 2/3 tests still green after the relocation.
2. Partition-wall tests pass against the vault, including priming: a priming dump in MSP mode contains nothing from the Personal partition (test scans for a planted canary note).
3. Cross-mode-safe allowlist exists, is enumerated, and adding to it fires a gate — tested.
4. Cite-a-run-ID works; promotion works; cross-mode citation resolves to a scope refusal — all tested.
5. Vault writes appear in the ledger like any gated capability run. STATUS.md updated.

## Out of scope

Learning capture/consolidation (Sprint 11), vault search/RAG sophistication beyond what ai-memory-vault ships, any vault UI (HUD comes separately).

## Handoff notes for the next agent

Sprint 11 (learning) builds directly on T4.5's gated write path and Sprint 4's Job-note shape. If priming assembly or the allowlist mechanism ended up anywhere surprising, flag it in STATUS.md. Also note vault size/perf observations — priming cost grows with the vault and Sprint 10's model routing will care.
