# Deferred Backlog

Everything the PRD explicitly defers (P2s and trigger-conditioned work), kept out of the sprint sequence so sprints stay achievable. Nothing here blocks a milestone. Each item names its **activation trigger** — the concrete condition under which it graduates into a new sprint brief. When a trigger fires, write a sprint brief in `docs/sprints/` following the existing format, link it from `build-plan.md` §3, and move the item out of here.

| Item | Requirements | Activation trigger | Notes |
|---|---|---|---|
| Second machine: Tailscale + NATS activation, ADT enrollment of a remote worker | FR-WORK-1, G4, FR-MON-4 | A specific MSP task genuinely needs a second machine (PRD NG1, phase 8) | The seams exist from S1/S9; decisions.md: "scaffolded, not activated". FR-MON-4's dashboard-reach pattern (multi-profile switcher + remote gateway) is the first slice, ahead of full enrollment. |
| Messaging-gateway command surface (Telegram/Discord/Slack approvals & status) | FR-VOICE-4 | Operator repeatedly needs approvals away from HUD/voice; Hermes worker (S9) live | Capability registers in S9; this item is the user-facing surface. Gate remains ADT's regardless of platform (FR-GOV-6). |
| Spatial branch: barehands board (Monitor C) | FR-SKIN-4, FR-MON-3 | Event bus + Monitor B real and stable; operator wants gesture surface | barehands is AGPL — S0 audit conclusion applies. Consumes S8's presentation bridge. Media-jail security boundary ports with it. |
| HoloLens 2 endpoint | FR-SKIN-4, NG2, PRD phase 11 | Barehands slice proven; HoloLens LAN relay can subscribe to the event bus | Long-term endpoint of the Spatial monitor; `hololens-jarvis` (kalbry) is the source project. |
| Reflexive self-healing | FR-LEARN-3 | Heartbeat/health-check infrastructure running (arrives naturally with worker fleet work) | Repairs Coordinator's own infra through the same mutation-governance path; never reports a failure as fine. |
| Seed capability catalogs (Security / Finance / Marketing-Sales-Product divisions) | FR-CAP-4 | MSP, Financial, or Revenue Research mode needs breadth beyond hand-registered capabilities | From agency-agents' MIT catalog via its converter pipeline. Adapt, don't bulk-import (NFR-3). |
| Multi-model team pattern (advisor/orchestrator/worker) | FR-LLM-4 | A real task needs a multi-model team | Stateless worker briefs; stronger model only at plan-review and pre-delivery; explicit never-silently-exceeded budget. |
| Capability-as-MCP formal plugin spec | FR-CAP-5 | A second MCP-wrapped capability exists (first lands in S10) | Mode, face, theme, model-provider specs land in S10; capability waits for its second example. |
| Rainmaker SQL Server integration | NFR-6, decisions.md open item | First real MSP capability needs client/asset data | Line-of-business *source*, never the coordination ledger. Decide then; record in decisions.md. |
| "Wanted but unavailable" capabilities from discovery interviews | — | Accumulated during S3/S7 interviews | Review after M2; register the ones worth building, through the normal capability path. |
| Productization (schemas → shippable plugin ecosystem) | NG3 | Deliberate owner decision, **after** the AGPL question is conclusively resolved for distribution | The door is designed open, not walked through. |
