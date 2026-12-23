# Prepare independent verification

Load this at LOOP's verification step, not at startup. Run configured
automated checks first: known FAIL returns to the repair/budget step;
BLOCKED stops. Do not spend an independent review on either. When automation
is inapplicable, use the agreed independent source checks or rubric.

## Review package

LOOP step 3 applies **before starting or delegating each task**. Save
`git rev-parse HEAD` as its full BASE in the run ledger. Never use `HEAD~1`
as BASE. That drops every change before the last commit of a task.
For the first independent review use the entire task, including any repairs
made during self-check. For a fix review use the last independently reviewed
HEAD as the range start and include its open findings in the packet.

Record the candidate HEAD. Confirm the range covers all task changes and the
protected artifact matches it, including new files. Stop on missing or
uncommitted work, a wrong base, or a range that would expose secrets or
private maker history. Never silently trim the diff. Missing inputs mean
BLOCKED. An approved criteria change requires a full task review.

Set `BASE` to the recorded range start and `PACKAGE` to a new path outside
the protected root for this round. Redirect to one file. Keep it out of the
maker's context. If any command fails, do not dispatch a partial package.

```sh
tip=$(git rev-parse HEAD) &&
test "$(git rev-parse --verify "$BASE^{commit}")" = "$BASE" &&
test "$BASE" != "$tip" &&
git merge-base --is-ancestor "$BASE" "$tip" &&
{
  git log --format='%H %s' "$BASE..$tip" &&
  git diff --stat "$BASE..$tip" &&
  git diff --no-ext-diff --no-textconv --binary -U10 "$BASE..$tip"
} > "$PACKAGE"
```

For work outside Git, record frozen before/after version IDs and supply one
equivalent package with change history, inventory and a complete comparison
in context. For a new artifact use an explicit empty starting version.

## Frozen handoff

1. Fill `verify/PACKET.md` into a separate frozen handoff: original task/scope,
   criteria, relevant quality bar/rules, exact check commands and prerequisites,
   artifact identity, and write boundaries. Copy criteria from active memory,
   not its full log. Resolve placeholders; omit maker reasoning, diagnoses,
   attempt history, and persuasion. Required context must not be omitted.
   Write a separate factual maker report with task and version IDs, changed
   paths, checks run, results and evidence locations. Omit reasoning and chat.
2. Protect deliverables, tests, criteria, and verification instructions. Prefer
   a clean artifact directory. Otherwise declare exclusions for bookkeeping,
   disposable caches/dependencies, and secret-bearing paths before baselining;
   never read secrets to hash them. Exclusions cannot hide acceptance inputs
   or deliverables. Freeze criteria separately if live memory is excluded.
3. Store the content baseline outside the writable artifact. Record its
   SHA-256 and the SHA-256 of each handoff file in the trusted dispatch,
   outside those files and the root. Freeze referenced external inputs too.
   `verify/integrity.py` optionally detects added, removed, and changed files.
   Comparison detects differences; it does not prevent writes, sandbox checks,
   or detect transient writes later restored. Use host restrictions as needed.
4. Dispatch a fresh **verifier** session/subagent that neither made the work
   nor saw maker reasoning or conversation, preferably a different model family.
   Send exactly three files by path — packet, maker report and review package.
   Give access to the protected artifact, CHECKER, rules and external baseline
   through the verification environment. The checker must independently execute
   required checks and compare protected inputs/output before and after.
   Only predeclared disposable paths may change. Any altered handoff file, baseline,
   or protected artifact invalidates the result, even when tests pass; the
   checker never replaces a failing baseline.

## Results and repairs

Log both verdicts per criterion and task, evidence and overall outcome.
Require independent PASS on compliance and quality plus unchanged protected
content. Without a reviewer, retain SELF-CHECKED. A known failure overrides
blockers. For every “cannot verify from the diff” item, supply evidence
for independent checking or mark the criterion BLOCKED. Never clear it on
maker authority. Park observations about untouched work in this run's ledger
and report them to the human outside the fix loop.

On repair or an approved criteria change, invalidate prior evidence, prepare
a new frozen handoff and baseline, and retain retry history. Every fix after
review needs a fresh scoped re-review after step 5. Reporting may update
predeclared bookkeeping after review, but changing protected deliverables or
frozen criteria requires fresh verification. Keep the full evidence in a
linked archive. Keep the result, retrieval pointer and active counters in memory.
