# loop-kit

**Your coding agent shouldn't grade its own homework.**

A small set of Markdown files you copy into a project. They make a coding agent write down what "done" means before it starts, then hand the result to a separate session that never saw its reasoning. Works with Claude Code, Codex, Cursor, or any agent that reads `CLAUDE.md` or `AGENTS.md`. There's nothing to install.

```mermaid
flowchart LR
  freeze["Freeze the<br>pass criteria"] --> maker["Maker agent<br>does the work"]
  maker --> checker["Separate checker<br>judges the result"]
  checker -- "FAIL, with evidence" --> maker
  checker -- "PASS" --> human["A person reads<br>the output"]
```

## What it does

Coding agents often write something broken, run a shallow check they just made up, and report that they're finished. The session that made the mistake is also the one reviewing it, so it misses the same thing twice.

loop-kit splits those two jobs. The maker builds against criteria that were frozen before the work began. A fresh checker session gets the criteria, a factual report and the diff, then runs the checks itself. If anything fails, the evidence goes back to the maker. Only the checker's `PASS` counts as done.

<!--
Demo to record: a real run, about 30 seconds of terminal.
Show the frozen criteria in memory/PROGRESS.md, the checker returning FAIL with a traceback,
then the second round returning PASS. The wordstats example in docs/REFERENCE.md works well.
Save it as docs/images/run.gif and put it here.
-->

## Features

- **Frozen criteria.** Changing them mid-run needs a person's approval, and the change is logged.
- **Four verdicts.** `PASS`, `FAIL`, `BLOCKED` and `SELF-CHECKED`. A session that checks its own work can never get past `SELF-CHECKED`.
- **A failure budget.** One to five rounds, five by default. After three failed fixes the agent has to stop and ask a person about the design.
- **Change detection.** A short Python script hashes the protected files before and after review, so an edit made during review shows up.
- **A small footprint.** Tests fail if the files an agent has to read at startup grow past 8,500 characters.

## Does it work?

What has been run so far:

- **23 automated tests** cover the change detector and the size limits.
- **Three live probes with fresh agents** all gave the expected verdict. A correct file passed. A wrong file that contained a planted instruction failed, and the checker ignored the instruction. A task with no quality bar came back `BLOCKED`. ([record](memory/archive/2026-09-verification-contract.md))
- **The safeguards got cheaper to load.** Adding them had pushed the startup text from 8,881 to 21,702 characters. A rewrite brought it down to 7,959, and a separate review session passed the result. ([record](memory/archive/2026-09-context-budget.md))

The rest of the scenarios in [`verify/ACCEPTANCE.md`](verify/ACCEPTANCE.md) are written but haven't been run yet.

## Quick start

1. Click **Use this template** on GitHub, or run:

   ```bash
   gh repo create my-project --template geesanchez/loop-kit --private --clone
   ```

   Adding it to a project you already have? Follow [Install safely](docs/REFERENCE.md#install-safely) so nothing gets overwritten.

2. Fill in `context/VISION.md` and `context/ARCHITECTURE.md`: what the project is, and the exact commands that test it.
3. Open your agent in the project folder and say:

   > Follow LOOP.md as the maker and run the loop on this goal: …

Run the tests with Python 3 (no packages needed):

```bash
python3 -B -m unittest discover -s tests -v
```

## How it's put together

| Path | What's there |
|---|---|
| `LOOP.md` | The maker's steps, verdicts and retry rules |
| `CLAUDE.md`, `AGENTS.md` | Identical entry points for different agents |
| `context/` | Your project's goals, structure and rules |
| `memory/` | Current criteria, plan and progress, kept between sessions |
| `verify/` | The checker's instructions, the handoff template and `integrity.py` |
| `tests/` | Tests for the change detector and the size limits |

The maker and the checker load different files on purpose. The maker reads the goal, the rules and its own progress log. The checker gets three frozen handoff files and is told not to look for the maker's reasoning.

**The decision I'd explain first:** it's Markdown instead of a runtime. Agents already read Markdown, so one kit works across all of them with no adapter to maintain. The cost is that Markdown can guide an agent but can't force it to do anything. That's why a run without a separate checker tops out at `SELF-CHECKED`, and why the check that has to be exact, whether files changed during review, is a script.

## Limits

- It guides an agent. It isn't a sandbox.
- `PASS` means a separate session found evidence for every criterion. It isn't proof. Read the output.
- Weak criteria still let weak work through.

## Roadmap

Not built yet:

- Run the remaining scenarios in `verify/ACCEPTANCE.md` and publish the results.
- Run the tests on every push.
- Add one complete worked example, including the round that failed.

The full manual, including the handoff steps and the integrity commands, is in [docs/REFERENCE.md](docs/REFERENCE.md).

## License

MIT. See [LICENSE](LICENSE).
