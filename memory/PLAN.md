# Plan · [goal / frozen criteria IDs]

Use at LOOP step 3. Start or resume the run per [LEDGER.md](LEDGER.md).
Record the budget for each stable problem before execution. Plan risky steps
first. If requirements conflict, stop for a logged human decision.

## Global Constraints

Copy each project-wide requirement verbatim from the goal or specification.
Every step is bound by this block. Include it with any step handed off alone.

- [exact requirement]

## Step [number] · [decision or action] · [criterion IDs]

Repeat for each step. Supply enough detail to work from this step and the
shared constraints alone.

- **Interfaces** — consumes [input names, paths, signatures, formats and exact
  values], produces [output names, paths, signatures, formats and exact values].
  Identify absent inputs or outputs explicitly.
- **Check** — [command, comparison or rubric] → [expected observable result].

## Review Focus

Before execution, compare the goal with the planned checks. List the five
most likely implied input classes or failure modes still uncovered, most
likely first. If fewer exist, list all. If empty, write “Checked the goal
against planned checks and found no uncovered cases.” Add each check to its
owning step before starting. Keep the list for review.

| Rank | Input or failure mode | Expected behavior | Owning step and added check |
|---|---|---|---|
| … | … | … | … |

## Plan self-review

- [ ] Every frozen criterion maps to a step and check. Every focus item has a check.
- [ ] Each step settles an actual choice or action. Remove empty instructions and transcripts of the work.
- [ ] Inputs agree with earlier outputs in name, signature, format and value.
