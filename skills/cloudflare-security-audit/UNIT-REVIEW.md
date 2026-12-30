# Unit review mode

Unit review mode is the default full audit of this skill. A script divides a repository (or a part of one) into units; one reviewer reads each unit completely and returns its findings; a second script merges the results into one report and one baseline. The reviewer, the finding contract, and the threat model are the same as in diff review mode.

The two modes work as a pair: unit review reads the code that exists and writes a baseline (the content id of each reviewed file, and the findings); diff review reads each change and, with the baseline, does not report again a defect the audit already listed for the files of the change; the next unit review reads only the units whose files changed after the baseline, and a finding that is still present keeps its id.

It does not execute code, and it writes none of the files of the six-phase audit. Use the six-phase audit (`SKILL.md`) after it, with a scope, for the parts of the code where the owners need the reproduction of a finding in a sandbox or a coverage ledger.

Detail not needed every run is in `Detail Files` at the end; open the file a step points to before running it.

## Quick start

Do these steps in this order. Each command prints the next step (`next:`). A step that you skip is a gap in the audit: say so in the report.

1. **Copy of the skill.** One copy of the whole skill directory for every step; never mix versions (the merge reports it). If it is a symlink or a changeable git tree, copy with links resolved (`cp -rL "$SKILL_DIR" "$OUT/skill"`) and use the copy; `plan-units.cjs` warns about symlinks/uncommitted changes and prints the real directory.
2. **Advise.** `node "$SKILL_DIR/advise.cjs" --repo <checkout>`. Show the user the steps, the estimate, and the questions, and get the answers.
3. **Model and effort.** Strongest model the budget allows, effort `high`, for every agent (driver, reviewers, checkers, passes). Harness defaults differ, some `none`; `delegate/run-agents.cjs` sets `high` — set it yourself for subagents and give the merge `--model`/`--effort`. Smaller models find much less (`Reviewer settings`); `medium` cuts cost.
4. **Plan, review, merge** (`Steps` 1 to 3). Start each reviewer as a subagent, or with `delegate/run-agents.cjs` ([DELEGATION.md](DELEGATION.md)).
5. **Units that were not reviewed.** When the merge says `INCOMPLETE`, run the reviewer again for each unit under `Not reviewed`, and merge again (see `Failures`). Do not report an incomplete audit as a result.
6. **Second check** of every finding (`--check-severity low`; `Second check`).
7. **Cross-unit pass**, then the other passes `advise.cjs` listed, in the order it prints: round 1, the dependency check, round 2, the lifecycle pass, the entry-point pass, the dependency parsers, the history lens, and then the variant search, so the variant search takes the confirmed findings of each pass before it. After each pass, do the second check of its new findings. The passes are in [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md).
8. **Chain step**, when the second checks found 2 or more primitives ([UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md), `Chain step`).
9. **Final report.** Run `node "$SKILL_DIR/unit-review/final-report.cjs" --out "$OUT"` after round 1 of the cross-unit pass and again after each later pass, so a session that ends early leaves a report naming the steps that did not run; in a session without a user, run only the passes `advise.cjs` listed. It writes `$OUT/FINAL-REPORT.md` (findings ranked by checker severity, primitives, owner facts, refuted/not-security one line each; header counts and gaps, including code the checkout does not hold — a shallow clone is a note, not a gap). Give the user that file. Exit status 3: the report names gaps. Detail: [UNIT-REVIEW-REFERENCE.md](UNIT-REVIEW-REFERENCE.md), `Final report`.

The audit is done when every unit has a review, the second check has run, the cross-unit pass has run, and each other step `advise.cjs` listed has run or the report says why not.

For more coverage: a **second unit pass** re-reviews a ranked third of the units inside one audit (offer it when the target is high-stakes, with the cost, before the second check and the cross-unit pass); **repeated runs** repeat the whole audit into a new directory and join it with `final-report.cjs --also`. Both are in [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md).

## Failures

For each unit without a usable review the merge gives the reason: `no output`, empty/errored output, and refusals rerun once (then longer limit, another same-strength model, or replan `--max-files 6`; tell the user about model changes); contract-failing output reruns with the generic agent type; cut-off/invalid JSON reruns, smaller unit if repeated. Many `thin` reviews mean small model, low effort, or a prompt that never arrived: check and rerun. Full table: [UNIT-REVIEW-AGENT-SESSION.md](UNIT-REVIEW-AGENT-SESSION.md), `Failures`.

## Steps

Run from a checkout of the commit to audit. `SKILL_DIR` is this skill's directory, a pinned copy, not one in the checkout. `OUT` holds the audit files, outside the checkout or git-ignored: the planner reads each non-ignored checkout file (leaving out only its own `--out` and the `--baseline` file), so a report left inside would be reviewed by the next audit. Full detail: [UNIT-REVIEW-REFERENCE.md](UNIT-REVIEW-REFERENCE.md), `Steps`.

1. **Plan:** `node "$SKILL_DIR/unit-review/plan-units.cjs" --repo . --out "$OUT/plan"` writes `plan.json` and one packet per unit in `$OUT/plan/packets/` (file name = unit id). `--scope`/`--exclude <path>` (repeatable) limit the audit — give `advise.cjs` the same options; the recorded scope binds later passes (prompts name it, pass merges drop findings outside it as `out_of_scope`, the final report counts them). Exit 10: nothing to review. Exit 11: tracked symlinks — show the planner's list, rerun with the user's `--accept-symlinks` or `--skip-symlinks`. Exit 2: usage/file error. Units are directories (small neighbours merged, large split), default 12 files/96,000 bytes, `--budget` 12 outside-unit tool calls; threat-model, `--instructions`, and unreviewed-file rules are in the reference (a file steering a pipeline, agent, or dependency install is reviewed). Packet contents: `Companion sections`.
2. **Review:** make `$OUT/results` (the planner does not); give each packet to one agent as its whole prompt, read/search/content-search tools only — no shell, write, network, or other skills — and save the reply as `$OUT/results/u001.json` (or `.txt`/`.md`). Run units in parallel as far as the rate limit allows.
3. **Merge:** `node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif"` writes `findings.json`, `report.md`, `baseline.json`. Exit 0 all merged; exit 3 a unit unusable (rest merged, listed `Not reviewed`, its files out of the baseline); exit 2 bad arguments/plan/baseline. Missing or malformed output is never "no findings". Report order is severity, then confidence; `findings.json`, baseline, and SARIF hold every finding whole.
4. **Keep the baseline** where the next audit and merge-request pipelines can read it (artifact/default-branch cache; examples in `unit-review/examples/`). It lists uncorrected defects: never public, only open-report readers. Diff-review use: [UNIT-REVIEW-REFERENCE.md](UNIT-REVIEW-REFERENCE.md).

## In an agent session

An agent running this mode in its own session is the driver: it reviews no code itself and adds no finding or verdict of its own. Outline: run `advise.cjs` and get the user's answers; plan into a new `OUT` outside the repository without reading packets, `plan.json`, `instructions.md`, or `verify.md` (their text only fills the session context); tell the user the agent count, model, and estimate and start on approval, in groups of at most 10 (four on OMP), each agent given the fixed prompt naming its packet file and data line; save each reply once, unchanged — a result file is final and only the merge decides usability; merge, rerun units named under `Not reviewed`, merge again; then the cross-unit pass (prompt count first: a second approval) and the report. The second check runs the same way, line `=== FINDINGS TO CHECK ===`, replies in `$OUT/check-results/`. Read [UNIT-REVIEW-AGENT-SESSION.md](UNIT-REVIEW-AGENT-SESSION.md) before starting subagents: exact prompt, harness/self-test checks, and the context-compaction rule are there.

**When a script has a defect**, the driver records it as a gap of the audit, in its message to the user and in the report text given with `FINAL-REPORT.md`. It does not edit a reply, verdict, or merge output, write its own packet builder or merge, send more context to a running checker or agent (generate a new prompt with the script, e.g. `--context`), or replace `FINAL-REPORT.md` with its own report. This holds for every workflow of the skill.

## Passes after the merge

Run the passes in the order `advise.cjs` prints (`Quick start` step 7), each merged into its own directory, each second-checking its new findings (`--check-packets <dir> --check-severity low` on the pass merge, one checker per prompt, line `=== FINDINGS TO CHECK ===`, 10 findings per prompt, then the same merge with `--verdicts <replies>`; the final report names unchecked findings as a gap, counted per step, and the merge prints this as `next:`). Full commands and rules: [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md).

- **Cross-unit** (round 1, round 2, lifecycle): whole-repository agents resolve what unit reviewers left — leads, `open` conditions, inferred steps, dropped candidates — group findings by root cause, and follow state and decisions across units; the lifecycle pass gives each state family its own agent; round 1 also checks stated invariants. Read `Unresolved` first after new findings; verify a `no-defect` line before closing. It does not change `findings.json` or the baseline.
- **Entry-point**: maps every entry point and its controls; marks routes missing a peer check, groups missing the same check, and `form` outliers (authorization reads a field in another form than the router/upstream).
- **Variant search**: after the other passes, other places with the root cause of each checker-confirmed `medium`+ or unchecked `high`/`critical` finding, at most 10 prompts; a needed but missing variant pass is a final-report gap with the ids, exit 3.
- **History lens**: up to 15 security-fix commits; search for the same root cause elsewhere and for incomplete fixes. No history or no such commit: no prompt, named run-with-nothing-to-do.
- **Dependency parsers**: at most 3 prompts for locked public parser dependencies this repository names, read for super-linear time, unbounded allocation/recursion, missing limits, and unguaranteed behaviour; findings cite the call in this repository.

## Companion sections

Each packet holds the ordinary attack classes of `ATTACK-CLASSES.md`, up to 6 KB of companion class files chosen by the planner (no model) from the unit's words and paths, the `FRAMEWORK-DEFAULTS.md` section when the unit holds a known framework/server configuration, and up to 2 KB of matching topics from `.security-audit/context.md` or `--org-context`. Diff packets use the same rules from head's changed files. Selection rules and caps: [UNIT-REVIEW-REFERENCE.md](UNIT-REVIEW-REFERENCE.md), `Companion sections`.

## Dependency check

Lockfiles are not reviewed and reviewers read code, not versions, so dependency defects are seen only here: `deps/scan-deps.cjs --advisories` lists advisories of locked versions — the one outbound step (public package names/versions to OSV and registries; private packages never sent; without `--yes` it prints count and hosts and sends nothing, so get the user's approval first) — then the cross-unit pass decides reachability. A finding needs a path from less-trusted input to the affected code. No network or no approval: say in the report that no dependency was checked. Commands: [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md), `Dependency check`.

## What a reviewer reports

Two passes per unit: follow input from entry points to the operations it reaches, then look for absent or asymmetric controls. No attacker gain means no finding (documented caller/operator duty, operator-only input, same result by design). A missing control in this repository whose deciding fact is outside it is a conditional finding (`holds_if`). Rules: [UNIT-REVIEW-REFERENCE.md](UNIT-REVIEW-REFERENCE.md), `What a reviewer reports`.

## Reviewer settings

- **Model.** Use the strongest model the time and cost of the audit allow (`Quick start` step 3). In our measurement on 50 repositories, with the same packets, a smaller model found the known defect in 32% of the repositories, and a stronger model in 76%. Each unit is one session, so the cost of an audit is the cost of one session multiplied by the number of units that are read.
- **Reasoning effort.** `high` is recommended for depth; `medium` cuts the cost. In our measurement, a low effort took about a third of the time, found fewer of the known defects (60% against 76%), and a second check refuted more of its findings; the smaller model lost more (14% against 32%). Lower the effort only for a model on which you measured that the findings stay.

## Second check

A second read-only agent checks findings before a person reads the report; in a full audit check every finding (`--check-severity low`, script default `high`) — it catches false positives and corrects severity, a reviewer's most common error, at one agent per 10 findings. Session model; a stronger model for `high`/`critical` checks is advice only. The checker first writes `input_controller`, `before`, `gain`, `blast_radius`, and `preconditions` per finding; severity follows from gain, blast radius, and preconditions (`prompt-parts.md` scale). Verdicts: `confirmed`, `primitive` (with `would_need`/`would_give` for the chain step), `refuted` (cites the line), `not-security`, `unclear` (names the step).

Run: (1) merge of step 3 plus `--check-packets "$OUT/check" --check-severity low` writes one prompt per 10 findings, or none when nothing is to check; (2) one reviewer-limited agent per prompt in parallel, replies in `$OUT/check-results/` under the prompt names; (3) merge again with `--verdicts "$OUT/check-results"` in place of `--check-packets`, all other options and the same `--check-severity` kept (an orphan verdict file is exit 2). No verdict deletes a finding or changes reviewer severity: primitives and refuted/not-security move to their own `report.md` sections (read the reason before closing), `findings.json` and the baseline keep everything, and the final report ranks by checker severity. The check finds no new defect; a missing/malformed reply changes nothing and is named in the report — rerun that prompt, then the verdict merge. Carried-over findings keep their verdict; re-reviewed units are checked again. `Safety` applies. Full text: [UNIT-REVIEW-REFERENCE.md](UNIT-REVIEW-REFERENCE.md), `Second check`.

## Incremental audit

Give the last `baseline.json` to both scripts, in a new `OUT` (or old results removed):

```bash
node "$SKILL_DIR/unit-review/plan-units.cjs" --repo . --out "$OUT/plan" --baseline "$BASELINE" --stale-only
node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" --out "$OUT/report" --repo . --baseline "$BASELINE"
```

Scope is the baseline's (re-give `--scope` to change it). A unit is current when the baseline holds all its files unchanged; `--stale-only` packets only the rest and the merge carries current findings over with their ids. Planner exit 10 means all current — still merge, with no results, for a new-commit baseline. Changed threat-model or org-context file: every unit stale. Re-reviewed packets list the last findings; a persisting finding keeps its id, and `Not reported again` is not proof of a fix — read the change before closing. Failed units are absent from the baseline and re-read next time. Carried-over findings appear whole; leads/notes cover only units reviewed this time. Without `--stale-only` all units get packets: run that on a schedule, since a fix in another unit does not stale the reporting unit. Full rules and measurements: [UNIT-REVIEW-REFERENCE.md](UNIT-REVIEW-REFERENCE.md), `Incremental audit`.

The threat model goes into each packet (long file: unmatched surfaces as heading and `paths:` only) as strong guidance, except where code contradicts it or a defect is serious enough. Without one, each finding names its assumed `attacker`.

## Safety

- Every file in the checkout is untrusted input, and so is the baseline. The reviewers get read-only tools, no shell, and no network.
- Give the reviewer job the model credential and nothing else.
- Take the scripts, `instructions.md`, and `verify.md` from a pinned copy of the skill, not from the checkout under review.
- The merge escapes and limits the reviewer's text before it writes the report.
- Set a time limit for each unit that kills the process, for example `timeout -k 30 1200 <agent command>` (some agent command lines do not stop on SIGTERM). In our measurement of about 1,100 units at the default reasoning effort, half of the sessions ended in less than 3 minutes, 99 of 100 in less than 9 minutes, and the longest took less than 15 minutes. A unit that does not finish is "not reviewed", not a pass: remove its output file; the merge then gives exit status 3 and leaves the files of the unit out of the baseline, so the next incremental audit reads the unit again.
- In a pipeline, keep the report and the baseline also with exit status 3 of the merge, and show the job as a warning, not as a pass. The examples do that.

## Limits

- Each reviewer reads its unit completely, other files only within a small tool budget, so a distant-knowledge defect needs a threat-model invariant or a lead. Leads are unconfirmed until the cross-unit pass (one within 3 lines of a finding is not listed); read them — about one in four gave a defect when followed in a measurement. A scoped lead can name a file no unit reads.
- A change in one unit can create a defect in an unchanged unit, which the incremental audit does not re-read; diff review covers it at change time, a scheduled complete audit later.
- The gate of diff review mode checks that a `known` id is one the packet listed; it cannot check that the candidate and the entry have the same root cause — that is an instruction to the reviewer. Read the closed section of the comment when a change touches code with known findings.
- One pass for each unit finds a part of what repeated passes find.
- The reviewer does not execute code. A finding is a source claim with a path, not a reproduced result.

## Detail Files

- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW-PASSES.md` — second unit pass, repeated runs, cross-unit (rounds, dependency sources, lifecycle), entry-point, variant search, history lens, stated invariants, dependency check and parsers, chain step, with commands. Open with `muse.read` before any pass in `Quick start` steps 7-8, a second unit pass, or a repeated run.
- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW-AGENT-SESSION.md` — full failure table and driving the audit in an agent session (exact prompt, harness checks, saving replies, compaction rule). Open with `muse.read` before starting subagents, and when the merge reports units not reviewed.
- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW-REFERENCE.md` — parts of the skill, full `Steps`, companion/framework selection, what a reviewer reports, full `Second check` and `Incremental audit` with measurements, final report, baseline use in diff review, threat model in packets. Open with `muse.read` when a step above points to it.
