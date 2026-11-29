# A project record in four views

Most project notes are written in the order things happened and read in some other order: by project, by theme, by keyword, or by "why did we decide that". This page describes a record that files each fact once and lets a reader come at it from four of those directions. It is the record that [kbkit](https://github.com/xetenet/kbkit) lays down.

The four files are named `STATE_BY_PROJECT.md`, `STATE_BY_TOPIC.md`, `STATE_INDEX.md`, and `STATE_LINEAGE.md`. Every file name, command, and behavior on this page was checked against the `templates/` and `src/` directories of kbkit 0.1.6. The sample entries in the worked example are invented, and they pass `kb lint`; see "How to check the example" below.

This page is CC0. kbkit itself, and the template wording quoted from it, is MIT licensed.

## The problem

A person working with several AI coding sessions has a recurring loss: a session learns something (a decision, a deploy, a blocker, an identifier) and the next session cannot find it, or finds a stale copy, or finds it without the reason it was decided. The kbkit README states the goal as a record where "a fact is filed once in the place it belongs, another session can find it cold, nothing drifts stale without something noticing, and every 'verified' claim carries the evidence that produced it."

The four-view record is the first half of that: file once, find from several angles.

## The four views

| File | Organized by | The question it answers |
|---|---|---|
| `STATE_BY_PROJECT.md` | Project, then module, in numbered `§` sections | What is the full story of this system? |
| `STATE_BY_TOPIC.md` | Cross-cutting topics, lettered A to M | What do we know about security, decisions, deploys, or access across every project? |
| `STATE_INDEX.md` | Alphabetical A to Z keyword index, numbered entries | Where is the thing called X? |
| `STATE_LINEAGE.md` | Numbered `## L<n>` entries | How did we come to believe this? |

The templates number them "file 1" to "file 4" in that order. Use the real names.

**`STATE_BY_PROJECT.md`** holds the deep detail. Everything about one codebase stays connected, whichever session or date touched it. `§0` at the top is a quick reference: a standing DO-NOT-SHIP checklist, a table of load-bearing identifiers that must never be confused (with a status and a verified date for each), and a dated overall status. `§1` onward is one section per project, each with fixed subsections: identity and history, design decisions, security findings and fixes, deploy and release ledger, and open items.

**`STATE_BY_TOPIC.md`** regroups the same facts by theme so a thread that touched several projects reads as one narrative. Its topics are A deploy and release ledger, B security findings and fixes, all projects, C decisions log, D launch readiness, E protocol and data model, F messaging, integrations, external services, G design and UX, H keys, signing, and access, I privacy and data retention, J agent and session operations, K entity, legal, business, L open items, cross-project, and M infrastructure and development environment. Entries are short and cite the `§` in `STATE_BY_PROJECT.md` where the detail lives. Detail that belongs to a single project does not go here.

**`STATE_INDEX.md`** is a book-style index. One numbered entry per concept, named entity, incident, or tool, each ending with citations to `§` sections, topic letters, and `L` numbers. Numbers are stable; a related entry added later takes a suffix such as `12a`. The file's own rule is "index new concepts, not every session".

**`STATE_LINEAGE.md`** is the one that records something other than a fact. Files 1 and 2 record what is true and file 3 records where; this file records how the owner arrived at a conclusion: what prompted it, the dated steps, and where it landed.

### Related files that `kb init` writes

| File | Role |
|---|---|
| `OTHER_PROJECTS.md` | A registry of ventures that are not this project: one pointer entry each, with where its own record lives. Rules a side project teaches go in `STATE_BY_TOPIC.md`; its detail does not. |
| `ATTENTION.md` | Starts empty. The owner decides what goes in it; the registrar role never writes it. If it is non-empty, the session-start hook injects it ahead of everything else. |
| `ARCHIVAL_PROTOCOL.md` | The filing rules, the git rewind rules, the migration scaffold, and the rule that views are never sources. |
| `VERIFIER_PROTOCOL.md` | Sixteen pre-flight questions to answer before calling anything verified, and what a "verified" line must contain. |
| `SUNSET_PROTOCOL.md` | The close-out checklist; `kb sunset` checks its mechanical steps and prints the judgment steps. |
| `WORKING_AGREEMENT.md` | A short map that points at the rest. |
| `roles/registrar.md` | Standing orders for a scheduled role that keeps the record true. |
| `MANIFEST.json` | SHA-256 of every rule file. |
| `.gitignore`, `.githooks/pre-commit`, `.githooks/pre-push` | An allowlist-only ignore file and two hooks. |

The four state files and `OTHER_PROJECTS.md` are written once and then belong to the owner. The rule documents are hashed in `MANIFEST.json` and an edit to one shows up as drift (see "How lint, manifest, and verify keep it honest").

## Why one fact is filed once and found from four angles

`ARCHIVAL_PROTOCOL.md` section 2 sets the order. A session files a fact like this:

1. **`STATE_BY_PROJECT.md` first.** Find the `§` section the fact belongs to and add a dated bullet in the right subsection, at the same level of detail as its neighbors. Never append a dated block to the bottom of the file.
2. **`STATE_BY_TOPIC.md` only if the fact is cross-cutting:** a security finding, a decision attributed to the owner, a launch-readiness change, or anything on a theme that spans projects. Cite the `§` just written.
3. **`STATE_INDEX.md` only for a genuinely new concept.** Most updates fold into an existing entry.
4. **`STATE_LINEAGE.md` only when the fact meets the lineage bar** (below).
5. **Commit.**

So the detail exists in one place. The other files hold short pointers into it. This is why a reader can start from any of the four and reach the same fact: by project when they know the system, by topic when they know the theme, by keyword when they know a word, and by lineage when they need the reasoning. It is also what limits drift: when a fact changes, the place to correct it is the one place that holds it. The rule in the protocol is that wrong facts are "corrected in place with a dated note saying what was wrong".

The protocol adds filing rules that exist because of how AI sessions go wrong:

- Identifiers (addresses, hashes, versions, branch names) are copied byte for byte, never retyped.
- Status words (fixed, held, deferred, cannot-fix, undeployed, unverified) are never paraphrased. A deferred item keeps its exact status word every time it is touched, so a later edit cannot imply it shipped.
- Every entry carries an absolute date. "Yesterday" and "last session" are converted when filing.
- The record includes failures: the unfinished, the uncommitted with its path, the blocked and on whom, the tried-and-failed.
- A "noted for later" idea is never dropped. It is filed under the project's open items.
- If unsure where something goes, file it under the most specific `STATE_BY_PROJECT.md` section that exists. The topic file and the index can be reconciled later. A fact that never reaches `STATE_BY_PROJECT.md` is the one way to lose it.

## Lineage and context rot

"Context rot" is not a term kbkit uses. This section uses it loosely for two things that happen to an AI-assisted project over time: a session's working memory is compacted or ends, and a later session, with no memory of the reasoning, reopens or reverses a settled decision. kbkit addresses these with two mechanisms. Only the first is the lineage file.

**The lineage file keeps the path to a belief.** `STATE_LINEAGE.md` holds an entry only if the idea clears an inclusion bar. The bar, in the template, is that the idea:

- (a) changed behavior on a critical path (money, safety, or the integrity of data),
- (b) set architecture or protocol direction,
- (c) reversed a prior belief,
- (d) created standing infrastructure or a standing rule, or
- (e) was called a turning point by the owner.

Routine fixes stay out. Each entry is `## L<n>` followed by a **Chain** (dated steps from prompt to landing), **Links** (to `§` sections and topic letters), and **Status**. The file is append-mostly: when a traced idea evolves or is superseded, a dated addendum is added and the chain is never rewritten. Only the owner writes an `L` entry. The registrar role may propose a one-line candidate when a harvested fact meets the bar. So the next session gets the conclusion from `STATE_BY_PROJECT.md` and the reasoning from `STATE_LINEAGE.md`.

**Hooks keep a session from losing unfiled state.** With `kb hooks install --harness claude-code`, kbkit adds four entries to the harness settings: `SessionStart`, `Stop`, `PreCompact`, and `PostCompact`.

- At session start the hook injects `ATTENTION.md` (if non-empty) and `§0` of `STATE_BY_PROJECT.md`, capped at 9,500 UTF-16 code units, and points the session at `WORKING_AGREEMENT.md` and `ARCHIVAL_PROTOCOL.md`.
- Before compaction the hook asks the summary to include a section headed UNFILED STATE listing everything from the session that is not yet filed. After compaction it tells the session to file those items and to re-open the relevant state file before acting on any identifier from the summary.
- When the session tries to stop, the hook blocks it once if the newest of the four state files was last modified 4 or more hours ago. On the second attempt it warns and does not block again. A file `.kb-skip-until` whose first line is an RFC 3339 time opts out until that time.

`kb selftest` includes a row, `hooks.start+stop+compact+install`, that drives these cases and passes. The stop check reads file modification times, not git history.

What kbkit does not claim: it does not measure how much a project suffers from context rot, and we found no measurement in the repository of whether lineage or the hooks reduce re-opened decisions. The mechanisms above are what the code does.

## How lint, manifest, and verify keep it honest

A record kept by models degrades in specific ways: references that point at nothing, undated claims, an index that stops matching the files it indexes, a rule that was quietly softened, and a key pasted into a note. Three commands check for these.

### `kb lint [--strict] [--staged]`

Checks the record's structure. From `src/lint.rs`:

- **Every `§` reference resolves** to a heading in `STATE_BY_PROJECT.md`. This is checked in all four state files and `OTHER_PROJECTS.md`. Error.
- **Every `L` reference in an index entry's citation tail resolves** to an `## L<n>` heading in `STATE_LINEAGE.md`. The citation tail is the text after the last em dash on the line, so "an L1 chain" in prose is not treated as a citation. Error.
- **Dates.** Every bullet in a state file needs a calendar-valid `YYYY-MM-DD` date, and relative-date words (yesterday, tomorrow, last week, next week, last session, this morning, tonight, earlier today, last night) are flagged. Warnings, so an existing record can adopt the tool and pay the list down. `--strict` makes warnings fail.
- **Index freshness.** If `STATE_BY_PROJECT.md` or `STATE_BY_TOPIC.md` was committed (or, outside git, modified) more than 60 seconds after `STATE_INDEX.md`, a warning asks whether a new concept went unindexed.
- **Key-shaped strings.** PEM private keys, base58 secret keys, 64-byte JSON arrays, `0x` private keys, common API token prefixes, JWTs, and 12- or 24-word lowercase seed-phrase lines are errors. The scan reports the pattern name and line number and never prints the matched text. It covers the files kbkit tracks by name and `archive/`, and with `--staged` the staged blobs too.

The generated `.githooks/pre-commit` runs `kb lint --staged`, so a dangling reference or a key-shaped string blocks the commit. The generated `.githooks/pre-push` refuses every push. The record repository has no remote by design, and `kb verify` also fails if it finds one.

### `kb manifest` and `kb verify`

`MANIFEST.json` holds the SHA-256 of eight rule files: `ARCHIVAL_PROTOCOL.md`, `VERIFIER_PROTOCOL.md`, `SUNSET_PROTOCOL.md`, `WORKING_AGREEMENT.md`, `roles/registrar.md`, `.gitignore`, `.githooks/pre-commit`, and `.githooks/pre-push` (and `kbkit.toml`, if present). `kb verify` recomputes them and reports each as unchanged, MODIFIED, or MISSING. It also reports a remote on the repository and a hook that is not executable in the git index or on disk. Outside a git repository it says UNVERIFIED.

The point is that a rule changed by a model is a visible event. After a deliberate edit, `kb manifest accept` re-baselines the manifest and prints the new hash, which the protocol says to record in `STATE_BY_TOPIC.md` topic C with the date and reason. A rule that changed without that note is drift, not an update. The manifest hash at install is already written into topic C by `kb init`.

### `kb selftest`

kbkit does not ask to be trusted that these checks work. `kb selftest` builds a throwaway record in a temporary directory and, for each control, applies a change that must make it fail and then a restore that must make it pass. The output table has a red column and a green column; a baseline with nothing to fail prints `n/a` in the red column.

We ran the 0.1.6 build on 2026-11-28; it printed `selftest: PASS` and the following rows for the checks above:

```
lint.baseline                      n/a    yes    0 warning(s) on a fresh record
lint.section-ref                   yes    yes    mutation in STATE_BY_TOPIC.md
lint.lineage-ref                   yes    yes    mutation in STATE_INDEX.md
lint.secrets                       yes    yes    mutation in STATE_BY_PROJECT.md
lint.secret-in-non-utf8-file       yes    yes    key-shaped line in a cp1252 file is still caught
lint.lineage-prose-not-citation    n/a    yes    an L1 in prose outside the citation tail is not an unresolved reference
git.pre-commit                     yes    yes    key present only in the index is refused; a clean change commits
git.pre-push+verify.remote         yes    yes    push refused by the hook's own message and verify flags the remote; clean after removal
manifest.verify                    yes    yes    edited rule doc, deleted hook, and (on unix) a hook restored without its executable bit all detected; clean after restore
```

No selftest row mutates a record to trigger the date warnings or the index-freshness warning. The `registrar.run+apply` row does check that an undated proposal is rejected.

### The registrar

`roles/registrar.md` describes a scheduled role. `kb registrar run --transcripts DIR... --model-url URL` runs the daily pass: a coherence check through `kb lint`, a harvest of recent session transcripts for durable facts not yet in the record, and one-line lineage candidates. Model proposals are inserted after a named anchor line, linted, and reverted and rejected if lint fails. Every report ends with a section named "NOT checked this run". The weekly deep pass (a staleness hunt, a contradiction sweep, and an index audit) is listed as not done by the tool, for a reviewing session or the owner.

## Worked example

The project, the owner, and every entry below are invented. The project is called `orrery` and the owner is Ada, the names used in the kbkit README's quick start. Section numbers and file layout are the template's.

A session decides that gear ratios in the project are stored as exact fractions. It files the fact in four places.

`STATE_BY_PROJECT.md`, under `§1`, "Design decisions":

```
- 2026-11-28: Gear ratios are stored as exact fractions, never floats. Status: decided, not yet implemented. Decided by Ada (see L1).
```

`STATE_BY_TOPIC.md`, topic C, "Decisions log":

```
- 2026-11-28: gear ratios stored as exact fractions; status decided, not yet implemented (§1)
```

`STATE_INDEX.md`, under G:

```
3. **Gear ratios, exact fractions** (decision of 2026-11-28; status decided, not yet implemented) — §1; C; L1
```

`STATE_LINEAGE.md` (the decision meets bar (c), reversing a belief, and bar (a), integrity of data):

```
## L1 Gear ratios are exact fractions

**Chain:** 2026-11-26: a long simulated run drifted from the hand-computed positions. 2026-11-27: the drift traced to float rounding in the ratio table. 2026-11-28: Ada decided ratios are stored as fractions.
**Links:** §1; C.
**Status:** decided 2026-11-28; not yet implemented.
```

A later session that searches for "float" or "ratio" finds the index entry, follows `§1` to the decision, and follows `L1` to the reason. The status word "not yet implemented" is repeated unchanged in each file, as the protocol requires.

If `L1` were mistyped as `L999` in the index entry, `kb lint` would report `L999 does not resolve to a heading in STATE_LINEAGE.md` and the pre-commit hook would refuse the commit.

### How to check the example

We ran this on 2026-11-28 with a kbkit 0.1.6 release build. `kb init` needs settings chosen by a person first (it answered "first run" and exited without writing anything when run unattended), so we rendered the templates by hand into a scratch directory (replacing `{{PROJECT}}`, `{{OWNER}}`, and `{{DATE}}`), added the four entries above, and ran `kb lint --root <dir>`.

| Change to the scratch record | Result |
|---|---|
| The four entries above | `lint: 0 error(s), 0 warning(s)`, exit 0 |
| A topic entry citing `§99.9` | `ERROR   STATE_BY_TOPIC.md:43  §99.9 does not resolve to a heading in STATE_BY_PROJECT.md`, exit 1 |
| An index entry citing `L999` | `ERROR   STATE_INDEX.md:87  L999 does not resolve to a heading in STATE_LINEAGE.md`, exit 1 |
| A topic entry with no date, and one using the word "yesterday" | Two warnings, exit 0; with `--strict`, exit 1 |
| `STATE_INDEX.md` modified before the other state files (mtimes set by hand) | Two index-freshness warnings, exit 0 |

## Using it

Install kbkit and run the setup (`uvx xete-kbkit setup`, or see the [kbkit README](https://github.com/xetenet/kbkit) for release binaries with SHA-256 checksums and for building from source), then read `WORKING_AGREEMENT.md` in the record directory. The four-file layout is useful without the tool. A hand-kept record with the same files, the same filing order, and the same absolute-date and status-word rules gets most of the benefit. What you give up is the mechanical checks: unresolved references, missing dates, the index falling behind, a softened rule, a pasted key.

## Source files

In [xetenet/kbkit](https://github.com/xetenet/kbkit):

- `templates/STATE_BY_PROJECT.md`, `STATE_BY_TOPIC.md`, `STATE_INDEX.md`, `STATE_LINEAGE.md`: the four views.
- `templates/ARCHIVAL_PROTOCOL.md`, `VERIFIER_PROTOCOL.md`, `SUNSET_PROTOCOL.md`, `WORKING_AGREEMENT.md`, `roles/registrar.md`: the rules.
- `src/paths.rs`: the list of state files, rule files, and hook files.
- `src/lint.rs`, `src/manifest.rs`, `src/hooks.rs`, `src/selftest.rs`: the checks described above.
