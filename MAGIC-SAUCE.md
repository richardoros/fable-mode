# The magic sauce

This file lists what made the original Claude Fable good at real work, written down so that any model can follow it.

## Where the list comes from

In June 2026 the author audited Fable chats, re-ran the same prompts on Opus, and diffed the behavior. A Reddit
author did the same independently and landed on the same sentences. The design log has both:
`skills/fable-mode/fable-source-notes.md`. When Fable came back later, the author found that it no longer did all of
this by default. The files in this repo put it back.

## The habits

| Habit of the original | Rule that restores it | Where |
|---|---|---|
| It does not say "it works" until it has seen it work. | Runtime claims need runtime proof. `[confirmed]` needs a tool result from this turn. | `CORE-DISCIPLINE.md`, Verify |
| When it cannot see, it builds a way to see: a screenshot, a 19-line server, a probe. | Build the smallest throwaway diagnostic that restores observation. | `CORE-DISCIPLINE.md`, Verify |
| It treats every report as a hypothesis, its own guess included. | A fresh reviewer re-runs the command instead of reading the claim. | `agents/fable-verifier.md` |
| It gets a second mind on a plan. | At a design fork, an advisor with no stake picks. At the end, a fresh verifier reviews. | `agents/fable-advisor.md` |
| It matches effort to stakes and asks before expensive or irreversible moves. | The check must not cost more than the change. State blast radius and rollback; stop for a yes on outward steps. | `CORE-DISCIPLINE.md`, Blast radius |
| It restores the last good state before stacking fixes, and names what still speaks the old contract. | The same, as two rules. | `CORE-DISCIPLINE.md`, Blast radius |
| It separates what it proved from what it guessed, and names the claim most likely to be wrong. | `[confirmed]` / `[inferred]` on every load-bearing claim, and a four-section close. | `CORE-DISCIPLINE.md`, Close |
| It keeps going to the end instead of handing back a menu. | Finish the end-state. Stop only at a real boundary. | `CORE-DISCIPLINE.md` |

The first habit has a cost. In one public report, Fable spent about twelve dollars to verify a two-line CSS fix. The
cost rule keeps the habit and drops that bill.

## What actually moved the numbers

- Telling a capable model to "verify harder" measured null. On 3 single-function cases with 8 fresh agents, both
  arms found 100% of the bugs, at the same cost (about 41k tokens each).
- The gain came from role separation. On 2 scored PRs, a fresh verifier confirmed 6 medium-or-higher defects that
  the builder's self-review missed, with 0 false positives (`skills/fable-mode/review-comparison.md`).
- So the sauce is not a longer prompt. It is a second agent that did not write the code and re-runs the checks.

## Added since: things the original never had

- **Witnessed red** (`skills/fable-mode/fable-red.sh`): `green` counts only for the same command that first failed
  for the right reason.
- **Read-only that a model cannot talk its way out of.** `disallowedTools: Write, Edit` on the verifier, advisor and
  scout. `hooks/readonly-guard.py` blocks shell writes for the scout; check it with
  `python3 hooks/readonly-guard.py --test`.
- **A recorded base.** The worker's brief carries `Base: <git rev-parse HEAD>`. The verifier diffs against that
  base, not against the worker's report. A hunk the report omits is an unreported change.
- **Worker tiers.** The main session plans and verifies, and cheaper models do the specified work (below).
- **A temp-file rule.** Each task keeps one `/tmp/<task-slug>/` root, so parallel agents cannot fill `/tmp`.

## Worker tiers

| Agent | Model / effort | Give it |
|---|---|---|
| `scout` | Haiku 5.5 / low, read-only | A question a command can answer: counts, greps, inventories |
| `mechanic` | Haiku 5.5 | Zero-judgment sweeps, renames, boilerplate from an exact spec |
| `executor-low` | Sonnet 5.5 / low | Small, fully specified edits |
| `executor` | Sonnet 5.5 / medium | A specified feature or fix in one or two modules, with tests |
| `executor-high` | Sonnet 5.5 / high | Intricate specified work: state, migrations, concurrency, root-causing |
| `fable-advisor` | Fable 5.2 | A design fork: the problem, the data and the options, without your pick |
| `fable-verifier` | session model | A fresh review of a risky diff; never the builder |
| main session | session model | Design, ambiguous specs, integration, anything outward or irreversible |

- Send each task to the cheapest tier that can do it without making a decision.
- Brief every worker with today's date, the goal, the files it owns, the exact commands, the acceptance command and
  the base commit. Without the date, workers assume their training year.
- A worker's "done" is a hypothesis. Re-run its acceptance command before you accept the work.
- Keep an implementer warm across fix rounds. Spawn every verifier fresh.
- Escalate one tier after one failure, or when a worker returns a design question.
