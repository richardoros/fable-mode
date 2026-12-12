# fable-mode

A Claude Code skill for staged orchestration on genuinely multi-stage builds:
stage map, warm implementer / fresh adversarial verifier, witnessed-red TDD,
and re-verification on every change.

The load-bearing idea is **adversarial verification** — a fresh reviewer that
re-runs the command and reads the output instead of trusting a report,
including the builder's own confident guess. Stages and sub-agents without
that are theater and catch nothing. See `skills/fable-mode/fable-source-notes.md`
for the design log (sources reviewed, what was adopted/rejected, and why).

**Start with [`MAGIC-SAUCE.md`](MAGIC-SAUCE.md):** the habits that made the original Fable good at real
work, the rule or file that restores each one, what measurably mattered, and what was added since.

**Status (2026-12):** the author switched the full skill off on 2026-10-28, after the
results below. Its working parts stay in use. The stage map and the fresh verifier
pass now sit in the always-on rules (`CORE-DISCIPLINE.md`). The verifier agents read
`review-brief.md`, and the implementation agents call `fable-red.sh`. The skill still
works if you install it.

## Results (September–October 2026)

The skill runs on one hypothesis: a fresh verifier catches defects that the warm
builder's self-review misses. The pre-registered rule said: standardize the fresh
pass if it confirms 2 or more medium-or-higher defects that self-review missed.

| | Fresh only | Self only | False positives |
|---|---|---|---|
| Confirmed, severity ≥ med | **6** | 4 | fresh 0 / self 1 |
| Confirmed, low | 3 | 5 | |

Two scored PRs (about 65 files) from one project met the rule: **standardize the
fresh pass.** The fresh arm found what a builder's eye slides past: 3 tests that
still passed with the feature broken, and bugs that only its own fuzzer or probe
showed (a save that failed on 67 of 443,073 fuzzed ticks). Self-review found the
one high-severity bug. Use both. Full entries and limits:
`skills/fable-mode/review-comparison.md`.

## What changed in the 2026-12 update

- `agents/fable-verifier.md` now reads its brief from `~/.claude/...` instead of a
  hardcoded home path, which broke it on any other machine. `disallowedTools: Write, Edit`
  makes read-only mechanical, not just a sentence; `maxTurns: 80` caps a runaway review.
  It also has a temp-file rule.
- `review-comparison.md` holds the results above, the closure, and a pre-registered
  newest-model arm that never ran.
- `CORE-DISCIPLINE.md` adds the rules that earned their place since July, marked
  *(new)*: no partial validation, fresh evidence only, record a base before a
  verified task, altitude, systems, finish the end-state, and stop only at a real boundary.
- `SKILL.md` has a shorter description, so it costs less in the skill list.

## What's in here

- `skills/fable-mode/SKILL.md` — the skill itself.
- `skills/fable-mode/review-brief.md` — frozen, byte-identical review
  instructions given to both the self-review and fresh-review arms.
- `skills/fable-mode/review-comparison.md` — the live per-PR log measuring
  whether fresh review actually catches more than self-review (the one
  hypothesis this skill runs on).
- `skills/fable-mode/benchmark-fresh-review.md` — a pre-registered, not-yet-run
  controlled benchmark design for the same question.
- `skills/fable-mode/fable-red.sh` — a witnessed-red TDD harness: `red`
  requires the test to fail and saves evidence, `green` is only accepted for
  the byte-identical command that produced that red.
- `skills/fable-mode/fable-source-notes.md` — provenance-labeled research log.
- `agents/fable-verifier.md` — a custom Claude Code agent type: a fresh,
  read-only adversarial verifier preloaded with the frozen review brief.
- `agents/fable-advisor.md` — a read-only second mind for design forks; it gets
  the options without your pick and returns one recommendation.
- `agents/scout.md`, `agents/mechanic.md`, `agents/executor-low.md`,
  `agents/executor.md`, `agents/executor-high.md` — worker tiers from Haiku to
  Sonnet high effort. The executors write the failing test first through `fable-red.sh`.
- `hooks/readonly-guard.py` — the scout's Bash guard: blocks writes outside `/tmp`,
  including inside `bash -c`, heredocs, `xargs`, `find -exec` and `ssh`. Self-test:
  `python3 hooks/readonly-guard.py --test`.
- `MAGIC-SAUCE.md` — the original habits, the measured results, and the tier table.
- `CORE-DISCIPLINE.md` — the always-on operating discipline this skill
  assumes is already in force (verify-by-reexecution, blast-radius gating,
  etc.), extracted from a personal global CLAUDE.md so this repo is
  self-contained.

## Install

```
cp -r skills/fable-mode ~/.claude/skills/fable-mode
mkdir -p ~/.claude/agents ~/.claude/hooks
cp agents/*.md ~/.claude/agents/
cp hooks/readonly-guard.py ~/.claude/hooks/readonly-guard.py
python3 ~/.claude/hooks/readonly-guard.py --test
```

The `scout` agent calls the guard from its own frontmatter, so no `settings.json`
change is needed. Agent files load when a session starts; restart open sessions.

Then fold `CORE-DISCIPLINE.md` into your own always-on instructions (global
`~/.claude/CLAUDE.md` or project-level equivalent) — either merge its content
in directly, or point `SKILL.md`'s "Prerequisite" section at this file. The
skill's orchestration layer only pays off if that baseline discipline is
already active; it does not restate it.

## License

MIT — see `LICENSE`.
