# Loop-kit v2 draft · source audit

Before edits, the clean kit at `e159540d96928a912e0e79518d57ff442da6432c`
ran 23 tests with zero failures (`python3 -B -m unittest discover -s tests -v`).
This audit uses [Superpowers v7.1.0, MIT](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills).
Paths below start at that revision's `skills/`. SDD denotes
`subagent-driven-development/`, including its linked templates and references.

Read all 14 requested `SKILL.md` files in `using-superpowers`, `brainstorming`,
`writing-plans`, `subagent-driven-development`, `executing-plans`,
`test-driven-development`, `systematic-debugging`,
`verification-before-completion`, `requesting-code-review`,
`receiving-code-review`, `dispatching-parallel-agents`, `using-git-worktrees`,
`finishing-a-development-branch` and `writing-skills`.

## 1. Review package

**Source** · SDD `SKILL.md` §§1–3 under The Task Loop, `scripts/review-package`
(output block), `task-reviewer-prompt.md` § Diff Under Review.

Save the starting commit before work leaves the coordinator. Redirect the
entire range's commit history, file statistics and contextual patch into one
file so review covers every commit without filling the coordinator's history.

**MISMATCH** · SDD sends three paths **plus** global constraints. Its reviewer
template allows fetching a missing diff. The generic `requesting-code-review/SKILL.md`
§ How to Request even suggests `HEAD~1`, which SDD expressly rejects for tasks.

**ADAPTED** · Put constraints in the brief. Require all three files and give
the checker separately authenticated access to the artifact, rules and
external baseline. A missing package blocks review. Outside Git, use frozen
versions and an equivalent comparison so non-code work remains reviewable.

**Destination** · `LOOP.md` § Plan, `verify/MAKER.md` § Review package,
`verify/PACKET.md` § Task and scope.

## 2. Two verdicts and scoped fixes

**Source** · SDD `SKILL.md` §§3–5 under The Task Loop, `task-reviewer-prompt.md`
§§ Part 1, Part 2 and Output Format, `references/cannot-verify.md`,
`references/fix-loop.md` (scoped review and breaker), `re-review-prompt.md` § Scope.

The reviewer judges agreement with the brief separately from the quality of
the work. A follow-up inspects the correction against prior findings and looks
for regressions introduced by that correction. Unrelated observations go on
record outside the repair cycle.

**MISMATCH** · Upstream gives two task-level judgments and a different
per-finding fix verdict. Its controller resolves diff gaps, can park open
issues at the cap and can mark a task complete with parked issues. Its
reviewer templates discourage repeating the suite.

**ADAPTED** · Report both dimensions for each criterion and task, including
after a fix. Limit new findings to the fix diff while repeating every required
check and integrity comparison. Park unrelated observations only. A proven
failure still fails, and an unresolved evidence gap blocks the criterion
until independently verified. The maker cannot waive either.

**Destination** · `verify/CHECKER.md` §§ Procedure, Fix review and Output format,
`verify/MAKER.md` § Results and repairs.

## 3. Common rationalizations

**Source** · `writing-skills/SKILL.md` § Match the Form to the Failure and
`writing-skills/references/bulletproofing.md` § Build Rationalization Table,
SDD `SKILL.md` and `requesting-code-review/SKILL.md` § Common Rationalizations,
`verification-before-completion/SKILL.md` §§ Red Flags, Rationalization Prevention.

Pair likely shortcuts with the rule they would bypass. Put each reminder
where the responsible role decides whether to proceed.

**MISMATCH** · SDD separates a coordinator from an implementer. Its warning
about making fixes personally targets the coordinator. Loop-kit expects its
maker to repair the work and still obtain independent review.

**Destination** · `LOOP.md` and `verify/CHECKER.md`, both § Common rationalizations.

## 4. Plan format

**Source** · `writing-plans/SKILL.md` §§ Plan Document Header (Global Constraints
and Review Focus), Task Structure (Interfaces), What a Step Contains, Self-Review.

Carry exact shared requirements through the plan and state what each unit
needs and supplies. Rank five likely gaps in the planned checks and give each
an owner and a check. Scan the result for coverage, useful decisions and
consistent names and signatures.

**MISMATCH** · Upstream puts interfaces on tasks, which may contain several
steps, and copies exact values. The draft uses one self-contained block per
loop step, copies whole requirements and makes the empty focus check explicit.
Any conflict with frozen criteria goes to the human.

**Destination** · `LOOP.md` § Plan and `memory/PLAN.md` planning template.

## 5. Run ledger

**Source** · SDD `SKILL.md` §§ Setup and 5. Complete the task,
`references/resuming.md`, `references/fix-loop.md` (round entry),
`executing-plans/SKILL.md` §§ Setup, 4. Complete the task and Finish.

Identify the plan on line one and keep an isolated account of ranges,
reviews, attempts, decisions and deferred work. Recover position from that
account and commit history after context loss, skipping completed tasks.

**MISMATCH** · Upstream can share a plan ledger between executors, counts
up to five corrective rounds per task and removes the workspace at finish.
Its inline completion record can be based on tests alone.

**ADAPTED** · Keep a durable ledger per run, even for a repeated plan.
Only an independent PASS closes a task. Keep active counts in progress
across runs, count the initial failure per stable problem and preserve
human authority over criteria, scope and irreversible actions.

**Destination** · `memory/LEDGER.md` template and recovery rules, `LOOP.md`
§§ Plan, Iterate/stop and Report/memory.

## 6. Diagnosis before repair

**Source** · `systematic-debugging/SKILL.md` §§ The Iron Law, The Four Phases
(Phase 1 items 1–3, Phase 3 items 1–3 and Phase 4 items 4–5).

Read the whole failure, establish how to reproduce it and inspect recent
changes before suggesting a repair. Test a single explanation with a minimal
change. Three unsuccessful corrections warrant a design discussion,
particularly when each exposes a problem elsewhere.

**MISMATCH** · For an intermittent symptom the source calls for further
investigation. An explanation of non-reproduction alone cannot justify a
guess. The ledger evidence requirement and budget accounting are local.

**ADAPTED** · Charge each failed evaluation once, including the initial one.
Diagnosis costs no round. Stop at exhaustion or after three failed fixes,
whichever comes first. Human design guidance cannot reset consumption.

**Destination** · `LOOP.md` §§ Iterate/stop and Failure budget, `memory/LEDGER.md`
round record.

## 7. Claim and evidence

**Source** · `verification-before-completion/SKILL.md` §§ The Iron Law,
The Gate Function, Common Failures, Key Patterns and When To Apply,
`test-driven-development/SKILL.md` §§ Verify RED and Verify GREEN.

Match each statement to an observation that proves it, including implied
success. Read actual outputs and inspect the changes. Check the original
symptom, build and individual requirements on their own terms.

**MISMATCH** · The evidence skill specifies the current message. The
full-suite and named pre-existing failure rules come from Verify GREEN.
They differ from SDD's task-review testing directions.

**ADAPTED** · Require fresh evidence from this verification run, for this
artifact, including the full project suite for a test-success claim.
Use agreed sources and rubrics where automation does not apply.

**Destination** · `verify/CHECKER.md` § Claim → evidence. Each of the seven
changes also gets a host probe in `verify/ACCEPTANCE.md` and a README entry.
