# Fresh-vs-warm review comparison log — v2

Measures the one live fable-mode hypothesis: **does a fresh verifier catch defects the
warm builder's self-review misses on real PRs?** This is the only mechanism with any
evidence behind it (anecdotal: the Threadline build's FK/XSS/vacuous-test catches), and
the v1 log sat at 0 entries for lack of wiring. v2 fixes the wiring (SKILL.md →
"Measure the one live hypothesis") and upgrades the instrument: both arms now get
**byte-identical instructions** (`review-brief.md`, frozen v1) so the only variable is
warm-vs-cold context — the same control the parked ~1.5M-token benchmark
(`benchmark-fresh-review.md`) was designed around, obtained here for free.

## Which PRs to log

Log every PR where the session **authored a non-trivial code diff**: touches runtime
code and is more than a trivial edit (~30+ changed lines, or ANY diff on a risky path —
auth, migrations, money, concurrency, deletion). Docs/config-only PRs: skip. If a
qualifying PR ships without the protocol (time pressure, forgot), add a one-line
`SKIPPED — PR #n, reason` entry — unlogged skips are silent selection bias.

## Protocol (order is load-bearing)

1. **SELF first.** After the diff is final, the builder reviews its own diff using the
   brief in `review-brief.md`, verbatim. Write the findings into a log entry draft
   **now, before step 2** — self-review written after seeing fresh output is
   contaminated and must be marked void.
2. **FRESH second.** Spawn the **`fable-verifier` agent type** (`~/.claude/agents/`)
   with ONLY: spec/task description, the diff, repo path. It preloads the frozen brief,
   self-checks for contamination, and returns findings in log-entry format. Not the
   self-review, not the builder's session context. Same model as the builder unless
   deliberately varied; record the model per arm.
3. **Score at merge.** For every finding from either arm, record what happened by
   merge time (the mechanical criterion below). Then update the running tally.

## Scoring — mechanical, not judgment

A finding counts as a **confirmed defect** iff it changed the code before merge
(a fix commit) or was explicitly deferred with a backlog entry (`confirmed-deferred`).
A finding the builder dismissed with a stated reason = **false-positive candidate**
(mark `disputed` if the dismissal itself is shaky). A defect discovered post-merge that
neither arm caught = add to `missed-by-both` in the tally — the honest denominator.

Known biases, accepted and recorded rather than pretended away:
- *Builder-decides-fix bias*: the warm builder chooses whether a finding "changed the
  code." Mitigation: the fix/dismiss decision is visible in the PR; dismissals must
  state a reason in the entry.
- *Low n*: 5 PRs is a directional signal, not significance. The decision rule below is
  asymmetric because the payoffs are: a fresh pass costs ~100k tokens (measured: the
  2026-07-02 fable-verifier smoke test spent 102k on a 5-line diff — fixed overhead
  dominates, so real diffs won't scale linearly); one caught med+ defect saves a
  debug/incident cycle worth 10–100× that.

## Pre-registered decision rule (written before any entry exists — do not edit after)

Evaluate at **5 logged PRs**, hard stop:
- **Fresh-only confirmed catches (severity ≥ med) ≥ 2** → standardize the fresh pass
  for all non-trivial PRs.
- **Exactly 1** → keep the fresh pass for risky-path PRs only; extend the log to 10
  PRs (one extension, never more), then re-apply this rule with thresholds doubled.
- **0** → drop the fresh pass as a default; warm self-review suffices. Keep independent
  verification only where the always-on rules already demand it (irreversible/security).
- **False-positive guard**: if FRESH's false positives exceed SELF's by >3 across the 5
  PRs while fresh-only catches ≤ 1, fresh review is noise here — drop it regardless.
- Self-only catches are recorded too: if SELF beats FRESH, that's a real (and cheaper)
  answer — warm context helps more than independence. Report it, don't bury it.

## Entry template

```
## PR #<n> — <title>   (date, brief_version: v1)
- Task/spec: <one line>
- Diff size / risk path: <e.g. 4 files, +180/-40, touches auth: yes/no>
- Builder model: <model>  | Fresh model: <model>
- SELF findings: <each: file:line — sev — defect — [confirmed|inferred] — outcome: fixed|deferred|dismissed(reason)>
- FRESH findings: <same format>
- Fresh-only confirmed catches (THE SIGNAL): <list or none>
- Self-only confirmed catches: <list or none>
- False positives: self <n> / fresh <n>
- Cost: fresh arm ≈ <subagent count / rough tokens if visible>
- Post-merge escapes traced to this PR (fill in later if any): <none yet>
```

### EXAMPLE — fabricated, not data (PR #000)
SELF finds `app/x.py:42 — med — off-by-one in pagination cursor — [inferred] — fixed`.
FRESH finds the same, plus `tests/test_x.py:10 — med — test passes with feature
reverted (vacuous) — [confirmed: ran with revert] — fixed`. Fresh-only confirmed
catches: 1 (the vacuous test). False positives: 0/0. That entry moves the tally.

---

# Entries

Condensed from the working log. Project-internal paths and commit ids are left out; the
counts are unchanged. All three PRs come from one project: an original real-time strategy
game in Unity, built by agents, with deterministic simulation and versioned saves.

## PR 1 — Skirmish economy (2026-09-30, brief_version: v1)
- Diff: 49 files, +4,981/-62; touches saves and determinism.
- Builder: Opus orchestrator reviewing Sonnet implementers. Fresh: `fable-verifier` on the same Opus model. Contamination: none.
- FRESH-only confirmed catches:
  - med — a fallback order kept a dead target id, so a save taken at that tick failed validation, and the
    save path swallowed the error silently [confirmed: 67 bad ticks in 443,073 fuzzed steps, 0 in 83,712 legacy steps]
  - med — the enemy's start guard stood inside a relay's capture radius, so the enemy owned it at 5.1 s with the AI off [confirmed]
  - med — the test "enemy holds a relay" passed with the AI switched off (vacuous) [confirmed]
  - med — a friendly repair spell always failed on buildings, because every building centre counted as blocked [confirmed]
  - low — light sampling let a footprint reach about 0.38 m into the gap between two lights [confirmed]
- SELF-only confirmed catches: 3 low (save validation range checks; foundation damage erased on completion; hero return when encircled).
- Found by both: both bases destroyed in the same tick leave no winner.
- False positives: self 1 / fresh 0.
- Cost: one verifier run, about 2 h wall including a usage-limit pause. It wrote its own fuzzers.

## PR 2 — Fog of war (2026-10-01, brief_version: v1)
- Diff: about 16 files; touches saves, determinism, AI and rendering.
- Builder: Opus orchestrator reviewing a Sonnet implementer. Fresh: `fable-verifier` on Opus. Contamination: none.
- FRESH-only confirmed catches:
  - med — the per-unit sight test read its expected radius from the same table it tested, so changing three radii
    left the suite green [confirmed: mutation]
  - med (filed as a spec gap; the brief's scale rates it med) — a building destroyed from range stayed on screen and
    minimap as a ghost (6 of 8 probe kills) [confirmed: probe]
  - low — orders on a remembered target that died unseen turned into Stop, halting units and revealing the death [confirmed]
  - low — minimap fog checks sampled only symmetric points, so a flipped minimap passed [confirmed]
- SELF-only confirmed catches: 6 (1 high: old saves loaded with empty fog memory, so the enemy never attacked;
  3 med; 2 low).
- Found by both: a lost relay was forgotten by its former owner.
- False positives: self 0 / fresh 0.
- Comparability: three SELF fixes landed before the fresh arm's base commit, so the fresh arm could not re-find
  them. This inflates self-only.
- Cost: one verifier run, about 35 min wall.

## PR 3 — Wilds (2026-10-01) — not scored
- SELF findings were written (2 confirmed, mutation-backed), but the fresh arm never ran before the log closed.
  It does not count toward the tally.

---

# Arm C: newest-model fresh verifier (pre-registered 2026-10-03, never run)

- Question: does a fresh verifier on the newest model catch more than one on the session model?
- Gate: switch only at 2 or more extra sev >= med catches over 3 PRs with no more false positives.
- Result: 0 of 3 PRs ran before closure. By its own gate, the session model stays the default.

---

# Running tally (final)

- PRs logged: 2   | skipped-but-qualifying: 0
- Fresh-only confirmed catches, sev ≥ med (the signal): 6 (PR 1: 4; PR 2: 2)
- Fresh-only confirmed catches, low: 3 (PR 1: 1; PR 2: 2)
- Self-only confirmed catches: 9 (PR 1: 3, all low; PR 2: 6 = 1 high, 3 med, 2 low)
- Found by both arms: 1, as recorded at closure (PR 2). The PR 1 entry also lists one shared finding
  (same-tick double defeat) that the original tally did not count.
- False positives — self / fresh: 1 / 0
- Missed-by-both (post-merge escapes on logged PRs): 0

> Decision point: at 5 logged PRs, apply the pre-registered rule above. No
> peeking-based edits to the rule; no extensions beyond the single 10-PR case.

---

# Closure (2026-10-28)

- Closed at 2 of 5 logged PRs. The rule did not need the remaining 3: fresh-only confirmed catches at
  sev ≥ med already stand at 6, above the threshold of 2, and that count cannot fall. The false-positive
  guard needs 1 or fewer such catches, so it cannot fire. **Outcome by the rule: standardize the fresh pass.**
- Practice since then: the fresh verifier runs on every risky diff. Running it on all non-trivial PRs is a
  cost choice, about 100k tokens per pass.
- Limits: both scored PRs come from one project, and the builder decided which findings changed the code.
- Read the two arms as complements, not rivals: SELF caught the high-severity save bug, FRESH caught the
  vacuous tests and the bugs only a probe or fuzzer shows.
- The author switched the full skill off the same day. The stage map and the fresh verifier pass moved
  into the always-on rules. The verifier agents still read `review-brief.md`, and the implementation
  agents still call `fable-red.sh`.
