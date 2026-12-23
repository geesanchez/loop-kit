# LOOP — Maker protocol

Obey RULES.

1. **Classify:** restate the goal as BUILD, RESEARCH, CREATE, or PROCESS.
   If it cannot support checkable criteria, ask one focused question and stop.
2. **Define done (gate):** freeze criteria from goal and quality bar, assumptions
   and exact checks/rubrics in `memory/PROGRESS.md` before work. Changes need
   logged human approval. Missing inputs → BLOCKED.
3. **Plan:** use `memory/PLAN.md` (Global Constraints, step Interfaces and
   checks, Review Focus, self-review). Start/resume via `memory/LEDGER.md`.
   Before task work or delegation, log BASE (`git rev-parse HEAD` or version ID).
4. **Execute:** apply lessons. Minimize changes.
5. **Self-check (gate):** run configured automation. Record evidence.
   FAIL → step 7. BLOCKED → stop. Neither dispatches a checker.
   Passing → SELF-CHECKED. Without automation send finished work for
   independent source/rubric review.
6. **Verify:** now load `verify/MAKER.md`. Use a fresh verifier.
   No review → SELF-CHECKED. Missing evidence → BLOCKED.
7. **Iterate/stop:** log failure and check budget. Stop on PASS, exhaustion,
   missing access/input/approval or suspect criteria. Show defects to the human.
   Before proposing a fix, log Phase 1 evidence — full error/output read,
   consistent reproduction or why unavailable, recent changes checked.
   After 3 failed fixes per problem, STOP. Ask the human if faults moving
   elsewhere signal a design flaw.
   Otherwise test one hypothesis with the smallest change. Repeat step 5
   with a new round ID.
8. **Report/memory:** update run ledger and PROGRESS with outcome, evidence
   links, decisions and open work. DONE requires independent PASS. Human reads
   output. PROGRESS target ≤1,800 chars. Link history in `memory/archive/` and
   retrieve selectively. Keep active criteria, open decisions and counts even
   over target.

## Default criteria

| Type | Evidence |
|---|---|
| BUILD | Spec met; required tests, lint/types, end-to-end checks pass. |
| RESEARCH | Answer; source each claim; note conflicts/confidence. |
| CREATE | Rubric before drafting; independent mean ≥8/10, no score <6. |
| PROCESS | Checklist first; each item completed/escalated; counts reconcile. |

## Failure budget

Record integer 1–5, default 5. Reject others before work. Per stable unresolved
problem keep budget, failed count and round IDs. Charge each failed evaluation
once, including the initial failure (not a fix), regardless of assertions or
reviewers. BLOCKED costs zero. At limit stop and escalate. Never raise
or reset on resume, new session, relabeling, related symptoms, replanning
or approved criteria changes.

## Outcomes

PASS = independent compliance and quality on every criterion, fresh evidence,
protected content unchanged. SELF-CHECKED = maker checks passed only.
FAIL = proven failure, contradiction or protected change, even with blockers.
BLOCKED = missing input/check/evidence/permission or unclear criteria.

## Common rationalizations

| Excuse | Reality |
|---|---|
| Nearly meets the criteria | Each is binding. |
| I'll fix it and skip the checker | Repairs need independent review. |
| One more try will do it | Stop at the limit. |
| Too small to recheck | Review every fix diff. |
| Logging wastes time | The ledger survives context loss. |
