# Gate retrospective: reviewing the review gates

The gates review the code. A gate retrospective reviews the gates.

This page explains a practice we use in [xete-mcp](https://github.com/xetenet/xete-mcp), a repository whose working rules are written for AI coding agent sessions as well as people. It covers what the practice is, the failure it addresses, when to run it, the exact steps, an example built from commits that are public, and a copy-pasteable skill file. You do not need to know anything about xete to use it.

CC0. Copy it, change it, ship it.

## What a gate is

In this document a **gate** is an automated review step that a change has to pass before it lands. It runs without anyone remembering to run it. Four kinds appear in the xete-mcp repository:

- A **commit hook** ([`.githooks/pre-commit`](https://github.com/xetenet/xete-mcp/blob/main/.githooks/pre-commit)). When a commit on the trunk branch touches a path listed in [`.githooks/protected-paths`](https://github.com/xetenet/xete-mcp/blob/main/.githooks/protected-paths), the hook refuses it unless the same commit stages a review file named `reviews/DDR-*.md` that contains a `Verdict: SHIP` line and no `OPEN-GATE` marker. (A DDR is a "doubt-driven review": a written record of a claim, its assumptions, the attacks tried against them, and a verdict. The format is in [`.claude/skills/doubt-driven-review/SKILL.md`](https://github.com/xetenet/xete-mcp/blob/main/.claude/skills/doubt-driven-review/SKILL.md).)
- A **server-side check** ([`.github/workflows/ddr-gate.yml`](https://github.com/xetenet/xete-mcp/blob/main/.github/workflows/ddr-gate.yml)) that applies the same review-file rule to every pull request on a protected path, because a local hook can be skipped with `--no-verify`.
- A **secret scan** in the same pre-commit hook, and a gitleaks workflow.
- A **test suite** that runs on every pull request ([`.github/workflows/tests.yml`](https://github.com/xetenet/xete-mcp/blob/main/.github/workflows/tests.yml)).

Your gates will differ. The practice below applies to any automated check whose job is to stop a bad change.

## The failure this addresses

A gate is code, configuration, and a convention, so it fails the way those things fail. The dangerous failures make no noise. A gate that is switched off looks the same as a gate with nothing to complain about: both are green.

The skill names four failure modes:

| Failure mode | What it looks like | Direction of fix |
|---|---|---|
| Theater | Near-duplicate or thin review files, reflexive approvals | Strengthen the review requirement, or trim the protected paths. Pick one, never both. |
| Friction | False positives, gates on paths that do not need them | Narrow the patterns, or move enforcement later (at the pull request, not at each commit). |
| Holes | Commits on trunk that skipped the gate, no gate activity during work that should have triggered it | Widen the patterns, check branch protection, check that hooks are installed and executable. |
| Drift | The repository layout changed and the patterns did not | Re-derive the patterns from the current tree. |

Two more failures are less obvious. A gate can be weakened to relieve friction without anyone saying so. And a gate can be tolerated: someone grinds through a false positive, files nothing, and the same false positive costs the next person the same time.

A gate retrospective is a scheduled and event-triggered look at the gates themselves, with rules that force a weakening or a tolerated problem to be written down.

## When to run it

In priority order:

1. **A defect shipped on a protected path.** This is the gate's core failure. Run it immediately.
2. **An open issue labeled `gate-retrospective` exists.** In xete-mcp, a weekly workflow ([`gate-audit.yml`](https://github.com/xetenet/xete-mcp/blob/main/.github/workflows/gate-audit.yml), cron `0 14 * * 1`, Mondays 14:00 UTC) runs [`scripts/gate-audit.sh`](https://github.com/xetenet/xete-mcp/blob/main/scripts/gate-audit.sh). If the script exits 2 it opens or updates an issue titled "Gate audit findings — action required" with that label. If a later run exits 0 it closes the issue. Run the retrospective at the start of the next working session.
3. **A friction event.** A gate blocked or delayed legitimate work in the current session. Run it before the session ends. Do not just make a note.
4. **Monthly.** If none of the above has happened in about 30 days, run the audit script by hand and read the output. Silence can mean the gates are healthy or that people are routing around them. Check which.

## The audit script's four signals

`scripts/gate-audit.sh [days]` (default 90) prints a Markdown report and exits 0 when clean or 2 when it has findings. It looks at repository history for:

1. **Ungated commits.** First-parent commits on `main` that touch a protected path but do not add or change a `reviews/DDR-*.md` in the same change. The window starts no earlier than the date the protected-paths file was first added.
2. **Near-duplicate reviews.** Among the 10 most recently modified `reviews/DDR-*.md` files, any pair where the lines found in both files make up 70% or more of all the distinct non-blank lines in either.
3. **Thin reviews.** Any review file with fewer than 15 non-blank lines, or fewer than 2 non-blank lines under its "Doubts raised" heading.
4. **Context.** When the protected-paths file was last changed, and how many commits touched `reviews/` in the window. Zero commits adds a note, "Human judgment required"; on its own it does not make the script exit 2.

These thresholds are the script's own. They are a starting point, not a standard.

## The procedure

### 1. Gather evidence

Read the audit report (the issue, or a fresh run of the script). Also read:

- `git log --oneline -- reviews/`: how often reviews are written, and by whom.
- The specific friction or defect event, if one triggered this run.
- The time cost: roughly how long the gates added to the last three gated merges.

### 2. Diagnose against the failure modes

Match the evidence to the table above. Name one mode. If you cannot, say what evidence is missing.

### 3. Doubt the fix

A change to the gates is as consequential as a change to the code they protect, so review it the same way. Put the proposed change through a fresh-context adversarial review (a second session, or a subagent that sees only the diff and the claim, never your reasoning). Always raise three doubts:

- Does this fix weaken the gate to relieve friction? Weakening is sometimes right, but it has to be named as weakening, never described as "tuning".
- Does this fix add ceremony to relieve anxiety? That is also a failure.
- Will this change work when an agent runs unattended, or does it assume a person is watching?

### 4. Ship one improvement

Open a pull request that contains the change, the review record from step 3, and one line in the changelog. Re-install the gate files into any other repository that copies them, or list those repositories in the pull request body. Comment on or close the triggering issue with a link to the pull request.

### Hard rules

- **Never silently weaken.** Removing a pattern, downgrading a block to a warning, or relaxing a verdict rule needs an explicit statement, in the review record and visible to the human, that the gate is being weakened because its cost exceeded its risk.
- **Never silently tolerate.** Working through a false positive without proposing a fix is a violation.
- **One change per retrospective.** Several fixes in one change hide which of them did what. Choose the smallest fix that addresses the diagnosed mode.
- **A human ratifies gate changes.** Improvement pull requests can be proposed by an agent. A person merges them.

## Worked example

The three events below are in the public history of xete-mcp. They are read here through the procedure above. The commit history does not show that the retrospective skill was formally run on them, and one of the fixes (the first) bundled three changes where the skill asks for one. Treat this as an illustration of the method, not a record of it.

### Example 1: a gate that was installed and did nothing

**Evidence.** Commit [`faa6540`](https://github.com/xetenet/xete-mcp/commit/faa6540) (2026-08-05, US Pacific) reports a reproduced failure. The repository set `core.autocrlf=true` and had no `.gitattributes`, so a fresh Windows clone checked the hooks out with CRLF line endings. A hook starting `#!/bin/sh\r` and a patterns file whose lines end in `\r` match nothing. A fresh clone committed `pyproject.toml` (a protected path) with no review file, and the commit succeeded. The older working copy, which still held LF endings, blocked the same commit.

Earlier commits show the same family of failure. [`44ea473`](https://github.com/xetenet/xete-mcp/commit/44ea473) (2026-08-01) records that for an entire session the `pre-commit` hook was not executable. Git skips a non-executable hook, so the review gate and the commit-time secret scan did not run, while the repository's rules described them as enforcing.

**Diagnosis.** Holes. The gate was present and configured, and in some clones it did not execute.

**Doubting the fix.** [`35b263f`](https://github.com/xetenet/xete-mcp/commit/35b263f) shows what a fresh reviewer added. The first version of the test checked that the hook was present, executable, and had a shebang line, and all of those can be true of a hook that is only `exit 0`. An outside reviewer pointed out that the test did not assert that the gate blocks. The commit adds three behavioral tests against a scratch clone: a protected change with no review file must be refused; the same change with a `Verdict: SHIP` review must be allowed (a gate that refuses everything gets bypassed with `--no-verify` within a day); and at least one protected-paths pattern must match a real tracked file, so the gate cannot be armed and guarding nothing.

**The improvement.** `faa6540` made three changes for three independent causes: `.gitattributes` pins `.githooks/**` and `*.sh` to LF; the hooks are marked executable in the git index; and the hook now fails closed, so a missing patterns file blocks the commit instead of warning and exiting 0. The commit message says the same reproduction was re-run and the commit is now blocked. [`test_gate_integrity.py`](https://github.com/xetenet/xete-mcp/blob/main/test_gate_integrity.py) keeps the executable-bit and blocking checks in the suite; it does not test line endings or a missing patterns file.

**What the example shows.** "Installed" and "armed" are different properties. The only test that counts is one that has been seen to fail when the gate is broken: the commit message for `44ea473` says that `chmod -x` on the hook turns the suite red and `chmod +x` restores it.

### Example 2: the audit script reporting findings that were not there

**Evidence.** Commit [`b302182`](https://github.com/xetenet/xete-mcp/commit/b302182) (2026-08-05, US Pacific) found two bugs in `gate-audit.sh` itself. Each produced a guaranteed false finding, and a finding opens a GitHub issue, so the weekly job would have filed "action required" issues about non-problems.

- Signal 1 audited a fixed 90-day window without knowing when the gate was installed. It flagged 9 commits dated 2026-05-31 to 2026-06-15 against a gate created on 2026-07-05. Commits made before a gate existed cannot have bypassed it.
- Signal 3 ended the "Doubts raised" section at any line starting with `##`, which also matches its own `### D1` subsections. The counter switched off at the first doubt. The review for the spending-cap change (twelve doubts) was reported as having none.

**Diagnosis.** Friction, produced by the audit and not by the gate. Noise from an audit trains people to skim it. The script's own comment says that this is worse than not running it.

**The improvement.** The window now starts no earlier than the date the protected-paths file was added, and the report says when it has clamped the window. The section terminator is `/^## /`, which only matches same-level headings. The commit message reports that both directions were checked: the repository itself and a second one now exit 0, and a thin review file planted on purpose is still caught with exit 2.

**What the example shows.** A fix to an audit needs a test in both directions. Quieting a false positive is only acceptable if a true positive still fires.

### Example 3: a guard that passed because it found nothing

**Evidence.** [`reviews/DDR-endpoint-credential-leak-20260801.md`](https://github.com/xetenet/xete-mcp/blob/main/reviews/DDR-endpoint-credential-leak-20260801.md) records that a test meant to certify the absence of credential leaks searched the source for the literal text of three format placeholders (`{rpc_url}`, `{second}`, `{url}`). An earlier fix rewrapped those expressions, which deleted the text the search looked for. From then on the test matched zero sites and passed over the leaks that remained, and over a whole file it never opened.

**Diagnosis.** The failure-mode table has no row for this. It is closest to Theater, in a test and not in a review file: a check that reports success without being able to see what it checks.

**The improvement.** The DDR replaces the guard with a behavioral check that does not read the source, plus a structural sweep whose pass condition includes a minimum count of sites examined. A check that can pass over an empty set cannot fail.

## Copy-pasteable skill

This is the xete-mcp skill ([`.claude/skills/gate-retrospective/SKILL.md`](https://github.com/xetenet/xete-mcp/blob/main/.claude/skills/gate-retrospective/SKILL.md)), word for word, with four redactions: the name of a private repository (twice), the names of two people, and a rule number. Each is shown in square brackets. Nothing else was changed, so the text still mentions things from the original repository, such as `install.sh`, the README changelog and the `reviews/DDR-*.md` format; adapt those to yours. The format is a Claude Code skill (a Markdown file with front matter, kept at `.claude/skills/gate-retrospective/SKILL.md`). Without Claude Code it is still a checklist you can follow by hand.

It assumes you have an audit script that exits 0 when clean and 2 when it has findings, such as [`scripts/gate-audit.sh`](https://github.com/xetenet/xete-mcp/blob/main/scripts/gate-audit.sh), and a way of reviewing a change with fresh context, such as the [doubt-driven-review skill](https://github.com/xetenet/xete-mcp/blob/main/.claude/skills/doubt-driven-review/SKILL.md). Substitute your own.

````markdown
---
name: gate-retrospective
description: Self-improvement loop for the gate system itself. MUST be used when an open issue labeled "gate-retrospective" exists in the repo, when a gate false-positives or blocks legitimate work, when a DDR verdict later proves wrong (a shipped bug on a protected path), or monthly if none of those occur. Turns weaknesses in the gates into concrete improvement PRs against [private repository] instead of silent tolerance or silent weakening.
---

# Gate Retrospective

The gates review the code. This skill reviews the gates. A gate system that can't recognize its own failure modes decays into either theater (rubber-stamps) or friction (routed around) — both are silent.

## Triggers, in priority order

1. **A shipped defect on a protected path** — the gate's core failure. Run immediately.
2. **An open `gate-retrospective` issue** — the weekly audit found something. Run at session start.
3. **Friction event** — a gate blocked or slowed legitimate work in the current session (false-positive pattern, redundant ceremony). Run before session end; do not just note it.
4. **Monthly heartbeat** — if none of the above fired in ~30 days, run `scripts/gate-audit.sh` manually and retrospect on the output. Silence can mean health or mean routing-around; check which.

## The loop

### 1. Gather evidence
Read the audit report (issue or fresh `scripts/gate-audit.sh` run), plus:
- `git log --oneline -- reviews/` — DDR cadence and authorship
- The specific friction/defect event if one triggered this
- Time cost: roughly how long did gates add to the last 3 gated merges?

### 2. Diagnose against the known failure modes
| Failure mode | Evidence | Direction of fix |
|---|---|---|
| Theater | Near-duplicate or thin DDRs, reflexive SHIP | Strengthen review requirements OR trim protected paths — pick one, never both |
| Friction | False-positive patterns, gates on non-critical paths | Narrow patterns; move enforcement later (PR-level, not commit-level) |
| Holes | Ungated commits on main, zero gate activity during contract work | Widen patterns, check branch protection toggles, check hooksPath on clones |
| Drift | Repo layout changed, patterns didn't | Re-derive patterns from current tree |

### 3. Doubt the fix (meta-DDR)
Changes to the gate system are themselves protected-path-grade: run doubt-driven-review on the proposed change. Key doubts to always raise:
- Does this fix weaken the gate to relieve friction? (Weakening is sometimes right, but must be named as such, never smuggled in as "tuning.")
- Does this fix add ceremony to relieve anxiety? (Also a failure.)
- Will this change survive contact with an unattended agent session, or does it assume a human in the loop?

### 4. Ship the improvement
Open a PR against `[private repository]` containing: the change, the meta-DDR, and one line in the README changelog. Then re-run `install.sh` into affected repos (or note which repos need it in the PR body). Close or comment the triggering issue with a link.

## Hard rules

- **Never silently weaken.** Removing a pattern, downgrading a block to a warning, or relaxing a verdict rule requires an explicit "this weakens the gate because the cost exceeded the risk" statement in the meta-DDR, visible to the human.
- **Never silently tolerate.** Grinding through a false positive without proposing a fix is a rule-[number] violation (CLAUDE.md).
- **One change per retrospective.** Batch fixes hide which change caused which effect. Smallest fix that addresses the diagnosed failure mode.
- **The human ratifies gate changes.** Improvement PRs to this repo are proposed autonomously but merged by [name] or [name] — the gate system's own merge boundary is human.
````

### What was changed from the original

Exactly four redactions:

- The private repository that the original sends improvement pull requests to is replaced by `[private repository]` in the front matter description and in step 4.
- The two people named as the ones who merge are replaced by `[name] or [name]` in the last hard rule.
- The rule number in "a rule-6 violation (CLAUDE.md)" is replaced by `rule-[number]`. The reference to `CLAUDE.md` is kept: that file is public in [xete-mcp](https://github.com/xetenet/xete-mcp/blob/main/CLAUDE.md), and the [credential-leak review](https://github.com/xetenet/xete-mcp/blob/main/reviews/DDR-endpoint-credential-leak-20260801.md) linked in Example 3 already names it.

The original has three doubts in step 3 and says "meta-DDR" in two places. Both are kept as they are.

## Source files

All in [xetenet/xete-mcp](https://github.com/xetenet/xete-mcp):

- `.claude/skills/gate-retrospective/SKILL.md`: the original skill.
- `.github/workflows/gate-audit.yml` and `scripts/gate-audit.sh`: the weekly audit.
- `.github/workflows/ddr-gate.yml`, `.githooks/pre-commit`, `.githooks/protected-paths`: the gates.
- `test_gate_integrity.py`: tests that the gates are armed and that they block.
- `reviews/`: the review records.
