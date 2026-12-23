# [goal or plan path] · run [unique ID]

Copy this template to a new, durable `<run-directory>/ledger.md` outside
the protected root. Fill line one before work. Keep the run ID and location
in `memory/PROGRESS.md` alongside active criteria, decisions and retry
counts. Only the maker for this run may use this ledger. Never read or
write another run's ledger, even for a repeat of the same plan.

Save the filled plan as `<run-directory>/plan.md`. Keep it, evidence and
other private run files outside Git. Update `memory/PROGRESS.md` locally
even when tracked. Leave it and `memory/archive/` out of task commits.
Commit only named deliverables, tests and other required task files.

## Task [ID]

Append entries as events occur. Keep previous rounds.

- Before work or delegation — task BASE [full SHA]. At review — HEAD [full SHA],
  round [ID], reviewed range [base..head], evidence [path]. For a repair,
  keep the original BASE. After review use the last reviewed HEAD as fix base.
  Outside Git use immutable version IDs and the comparison location.
- Verdict — [round, task and criterion IDs], compliance [result], quality
  [result], overall [verdict], evidence [path], outstanding gaps [IDs].
  Mark complete only on independent PASS.
- Problem — [stable ID], budget [1–5, default 5], failed rounds [used/limit],
  counted round IDs [list], failed fixes [count and IDs], next action […].
- Phase 1 before proposing a repair — [full output read and evidence path],
  [reproduction steps and consistency or reason it cannot be reproduced],
  [recent changes checked]. Gather more evidence if the cause is unclear.
  Record one hypothesis, its smallest test and the observed result.
- Decision or ruling — [who, what, one-line reason, approval reference if needed].
  Escalate criteria conflicts. Record explicit human approval before changing
  criteria. A past decision cannot authorize a new irreversible action.
- Parked finding — [location, observation, why outside fix, recommendation].
  Include these in the report to the human. Never park a failed requirement.

## Recovery and counting

After context loss or compaction, trust this run's ledger and `git log`
(or frozen version history) over recollection. Confirm run identity and
ranges. Never re-dispatch a task marked complete. Resume the first unfinished
task at its recorded stage. If records conflict or are missing, stop and
reconcile with the human before retrying.

Mirror active counters and IDs in PROGRESS after each round. Carry unresolved
counts from PROGRESS into a new run without opening the prior ledger.
The initial FAIL consumes one round but is not a failed fix. Diagnosis and
BLOCKED consume none. Each failed repair evaluation adds one to both counts
once per problem. Stop at the budget or the third failed fix, whichever
comes first. After three failed fixes require a human design decision before
any further attempt within the remaining budget. Never reset either counter.
