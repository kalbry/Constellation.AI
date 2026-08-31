# Agent Handoff Protocol

This project is built across many sessions by whichever agent (human, Claude, or otherwise) picks it up next. The build survives only if every session starts from recorded state and ends by recording state. This document is the contract; it is mandatory, including for short sessions and abandoned/blocked sessions.

Three artifacts carry the state:

| Artifact | Role | Updated |
|---|---|---|
| [`STATUS.md`](STATUS.md) | Single source of truth for *where the build is right now* | End of **every** session |
| [`../sprints/sprint-NN.md`](../sprints/) | What each sprint is; briefs are living documents updated when reality diverges | When scope/reality changes |
| [`../decisions.md`](../decisions.md) | Why things are the way they are; settled calls are not re-litigated | When a decision is made or an open item resolves |

## Session-start checklist (pick-up)

Run this in order before writing any code or docs:

1. **Read [`/CLAUDE.md`](../../CLAUDE.md)** — repo map, conventions, hard rules.
2. **Read [`STATUS.md`](STATUS.md)** — current sprint, last session's summary, open blockers, in-flight work. This tells you what to do; the user's prompt tells you what they want — reconcile the two before acting.
3. **Read the active sprint's brief** in `docs/sprints/` — goal, tasks, exit criteria. If STATUS.md and the brief disagree, STATUS.md is newer; fix the brief as part of your session.
4. **Skim [`decisions.md`](../decisions.md)** — especially before proposing any architectural change. If your planned work contradicts a Settled decision, stop and raise it with the owner instead of building around it.
5. **Check the branch.** Work happens on the branch STATUS.md names (or the one you were given). Pull before starting: `git fetch origin <branch> && git pull origin <branch>`.
6. **Verify the build** (once code exists): run the test suite before changing anything, so you never inherit a red build unknowingly. If it's red on arrival, that's your first finding — record it in STATUS.md and fix or escalate before new work.
7. **Claim your work** — update STATUS.md's "In flight" section with the task(s) you're taking, so a concurrent or subsequent agent doesn't double-work them.

## During the session

- **One sprint at a time.** Work the active sprint's tasks. If blocked, record the blocker in STATUS.md and stop — don't wander into a later sprint's scope (its prerequisites aren't met by definition).
- **Traceability.** Every change serves a task in the sprint brief; every task cites its FR/NFR. Work that fits no task either extends the brief (small, in-goal) with a note, or goes to `docs/backlog.md`.
- **Decisions made mid-flight** go into `decisions.md` immediately, not into commit messages or your memory.
- **Gate code is sacred.** Any change touching approval-gate paths needs tests in the same commit. No exceptions; this is the project's one intolerable regression class (build-plan.md §5).
- **Commit style:** prefix with the sprint, e.g. `S4: wire priming to mode partition`. Push to the working branch; small, coherent commits over one giant one.
- **Ask, don't guess** on: anything decisions.md lists as Open, anything requiring the owner's accounts/infrastructure, anything that would loosen an approval posture, and anything licensing-related. Record the question in STATUS.md's blockers if the owner isn't available.

## Session-end checklist (handoff)

Do this even if the session ends abruptly, was tiny, or achieved nothing — *especially* then:

1. **Update [`STATUS.md`](STATUS.md)**: append a session entry using the [handoff template](HANDOFF-TEMPLATE.md) (inlined into STATUS.md, newest first), refresh the dashboard section (active sprint, exit-criteria checkboxes, blockers), and clear or reassign your "In flight" claims.
2. **Update the sprint brief** if reality diverged (scope cut, task added, approach changed) — the brief must describe what is actually being built.
3. **Update `decisions.md`** with anything settled or newly opened.
4. **Leave the tree clean**: commit and push everything, including work-in-progress (mark WIP in the message: `S5: WIP — reconnect replay, resume at hud/stream.ts`). Never leave uncommitted work in an ephemeral environment.
5. **State the next action** in your STATUS.md entry as an imperative a stranger could execute ("Implement T5.2 replay-from-id; the transport decision is in decisions.md; tests stubbed in tests/hud/replay_test"), not a vague "continue HUD work."
6. **Declare exit criteria honestly.** Check a sprint exit criterion only with the proving command/test named beside it. A sprint is Done only per build-plan.md §5's full Definition of Done.

## Escalation to the owner

Some work is structurally the owner's (kalbry): running discovery interviews as the real operator, accounts/credentials/infrastructure access, license-risk acceptance, soak-period daily use (Sprint 7), and any approval the gates themselves require. When you hit one:

- Prepare everything an agent *can* (checklists, fixtures, drafts, exact commands to run).
- Record it under **Blockers — owner action needed** in STATUS.md with what's needed and what it unblocks.
- Do not simulate the owner's answers, approvals, or infrastructure state. Ever.

## Concurrent agents

Default is one agent at a time. If sessions do overlap (e.g. parallel sprints S3/S4/S5 after S2):

- Claim tasks in STATUS.md's "In flight" **before** starting them; treat an existing claim as a lock.
- Parallel sprints work in separate top-level directories by design; coordinate any shared-file change (schemas, Coordinator seams) through a STATUS.md note before making it.
- Rebase/merge from the working branch before pushing; never force-push over another agent's commits.
