# Session Handoff Template

Copy this block into the **Session log** section of [`STATUS.md`](STATUS.md) (newest entry first) at the end of every session. Delete lines that genuinely don't apply; don't delete lines to save effort — an empty "Deviations: none" is information.

```markdown
### YYYY-MM-DD — <agent/session identifier> — Sprint <NN>

**Worked on:** <task ids from the sprint brief, e.g. T5.2, T5.3>
**Result:** <done / partial / blocked / abandoned — one line of what is now true that wasn't before>

**Commits pushed:** <short hashes + one-line messages, or "none">
**Tests:** <suite green? which new tests? any known-red and why>

**Exit criteria progress:** <e.g. "S5: 1,2 met (proven by scripts/demo-sprint1); 3–6 open">

**Deviations from the brief:** <what was built differently than written, and whether the brief was updated — or "none">
**Decisions touched:** <entries added/updated in decisions.md — or "none">

**Blockers:**
- <blocker — who/what it waits on — what it unblocks>

**Owner actions needed:**
- <specific, executable ask — or "none">

**Next action (imperative, for a stranger):**
<e.g. "Implement T5.4 STOP handling; the containment-reversal interaction is specified in the brief; start from coordinator/stop.py stub. Then check exit criterion 4.">

**Warnings / context the next agent needs:**
<sharp edges, half-finished refactors, surprising couplings, flaky tests — or "none">
```

## Rules of thumb

- Write for a stranger with zero memory of this session — they have only the repo and this entry.
- "Result" states what is **true now**, not what you attempted.
- Never check an exit criterion without naming its proof.
- If the session ended abruptly, a two-line entry (Result + Next action) beats no entry.
