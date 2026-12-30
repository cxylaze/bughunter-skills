# Unit review: reference

Reference detail for `UNIT-REVIEW.md`: the parts of the skill, the full steps, how packets are filled, what a reviewer reports, the second check, the incremental audit and its measurements, the final report, and how the baseline and threat model are used. Open the relevant section when a step in the main document points here.

## Parts

| File | Purpose |
|------|---------|
| `unit-review/plan-units.cjs` | Divides the files into units and writes one review packet for each unit. No dependencies. Runs no code of the repository. |
| `unit-review/instructions.md` | The reviewer's rules, method, and output contract. Each packet starts with it. |
| `unit-review/merge-units.cjs` | Checks each reviewer output, then writes the findings, the report, and the baseline. For the optional second check, it writes the prompts and puts the verdicts on the findings. No dependencies. |
| `attack-classes.cjs` | Copies the attack-class blocks from the class files into each packet and prompt: the ordinary classes of `ATTACK-CLASSES.md` for unit and diff reviewers, the lifecycle blocks for the lifecycle pass. One source for every workflow. |
| `unit-review/final-report.cjs` | Joins the reports of every step into one ranked report with the gaps of the audit. No agents. |
| `FRAMEWORK-DEFAULTS.md`, `framework-defaults.cjs` | The security defaults of known frameworks and servers, and the files and imports that detect their configuration. The planner puts the section of a framework into the packet of a unit that holds its configuration. |
| `unit-review/verify.md` | Instructions for the second check of the findings. The merge puts them at the start of each prompt for the checker. |
| `prompt-parts.md` | The rules, scales, and output fields that more than one prompt holds: the role, the read-only and data rules, the severity and confidence scales, the finding fields, and others. The scripts put each part into each prompt in the place of `{{NAME}}` (`attack-classes.cjs` `withParts`): one source for the reviewers, the checkers, and the agents of each pass. A test fails when the text of a part is also in another file. |
| `unit-review/chain.md` | Instructions of the chain step. |
| `unit-review/cross-unit.cjs` | Writes the prompts of the cross-unit pass from the merged findings, and merges the replies. No dependencies. |
| `unit-review/cross-unit.md` | Instructions of the cross-unit pass. The script puts them at the start of each prompt. |
| [DELEGATION.md](DELEGATION.md), `delegate/run-agents.cjs` | How to start the agents when you cannot start subagents, the limits of each agent, and a reference script for one harness. |
| `unit-review/examples/` | A job for GitLab CI and a workflow for GitHub Actions. They run this mode on the default branch and keep the baseline. |
| [THREAT-MODEL.md](THREAT-MODEL.md) | Format of the threat model file in the reviewed repository. |

## Steps

Run these from a checkout of the commit to audit. The commands use two variables:

- `SKILL_DIR` is the directory of this skill (the directory that holds `UNIT-REVIEW.md`). Use a pinned copy, not a copy in the checkout under review.
- `OUT` is a directory for the files of the audit. Use a directory outside the checkout, or one that git ignores. The planner reads each file of the checkout that git does not ignore, so a report that stays in the checkout is reviewed as a file of the repository by the next audit. The planner leaves out only its own `--out` directory and the `--baseline` file. A pipeline that keeps files only from the job directory does the work in a directory outside the checkout and copies `$OUT/report/` into the job directory when the audit is done (`unit-review/examples/` shows it).

1. **Plan.**

   ```bash
   node "$SKILL_DIR/unit-review/plan-units.cjs" --repo . --out "$OUT/plan"
   ```

   The output is `$OUT/plan/plan.json` and one packet for each unit in `$OUT/plan/packets/`. The name of a packet file is the id of its unit: `u001.md` is the packet of unit `u001`. Use `--scope <path>` (one or more times) to audit a part of the repository, and `--exclude <path>` (one or more times) to leave a directory or a file out, for example a large tree of UI pages. Give `advise.cjs` the same options for its estimate. `plan.json` records an excluded path as `!<path>` in `scope`. `plan.json` and `findings.json` record the scope; every pass after the unit review keeps to it: each prompt names it, the merge of a pass drops a new finding at a file outside it (`out_of_scope` in `cross-unit.json`), and the final report counts those. Exit status 10 means that no packet is written: no file is left to review. Exit status 11 means that git tracks symbolic links in the repository: show the list that the planner prints to the user, and run again with the flag that the user chooses: `--accept-symlinks` to follow the links, `--skip-symlinks` to read none (SKILL.md, `Universal execution safety`). Exit status 2 is a usage or file error.

   A unit holds the files of one directory. Small neighbour directories go into one unit, and a large directory becomes more than one. The defaults are 12 files and 96,000 bytes for each unit (`--max-files`, `--max-bytes`). `--budget` sets the number of tool calls that the instructions allow a reviewer for the files outside its unit (default 12). The planner uses the threat model file at the first standard path that exists, else a tracked file with a threat model name ([THREAT-MODEL.md](THREAT-MODEL.md)). `--threat-model <path>` names a file at another path, and `--no-threat-model` plans without one. When a `paths:` entry of the threat model matches no file of the checkout, the summary of the planner and the report name the entry: correct it in the file. `--instructions <file>` gives other reviewer instructions than `unit-review/instructions.md`. `--help` lists all options. Files that are vendored, generated, minified, binary, tests, or documentation are not reviewed, and neither is a file that is not code or configuration. The path rules are those of diff review mode ([DIFF-REVIEW.md](DIFF-REVIEW.md), `Limits`): a text file that steers a pipeline, an agent, or the install of dependencies is reviewed in both modes. A repository with many such files (a collection of agent instructions or of prompts, for example) gets about one more unit for each 12 of them: in a measurement on six repositories where this rule added files, the audit had a third more units and a third more session time, and it found the known weaknesses as before. Use `--scope` when those files are not the subject of the audit. `plan.json` gives the count and the first files for each reason.

2. **Review each unit.** Make the directory `$OUT/results`: the planner does not make it. For each packet, give the packet to one agent as its whole prompt. Give the agent file read, file search, and content search tools on the checkout, and nothing else: no shell, no write, no network, no other skills. Save its final reply in `$OUT/results/` under the id of the unit: `$OUT/results/u001.json` (or `.txt`, or `.md`) for the packet `u001.md`. The merge reads the JSON object, text that contains it, or the JSON or stream-JSON output of an agent command line. The units are independent: run them in parallel as far as the rate limit allows.

3. **Merge.**

   ```bash
   node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
     --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif"
   ```

   The output is `findings.json`, `report.md`, and `baseline.json` in `$OUT/report/`. Exit status 0: all units are merged. 3: at least one unit has no usable output. The other units are merged, the report lists the unit under `Not reviewed`, and its files are not in the baseline. 2: bad arguments, plan, or baseline. A missing or malformed output is never read as "no findings".

   The report lists the findings by severity, and by confidence in each severity: read it from the top. A `low` finding with a confidence below `high` has one line in the report, because its reviewer inferred a step or did not confirm the path. `--show-low medium` or `--show-low low` gives such a finding its whole description. `findings.json`, the baseline, and the SARIF file always hold every finding whole.

4. **Keep the baseline.** Store `baseline.json` where the next audit and the pipeline of each merge request can read it: a pipeline artifact or a cache entry of the default branch. The file lists defects that are not corrected yet. Do not put it into a public repository, and let only the persons read the stored file who can read an open security report. `unit-review/examples/` holds a job for GitLab CI and a workflow for GitHub Actions that run the audit on the default branch, keep the baseline, and give it to the next audit. The pipeline examples of diff review mode (`diff-review/examples/`) have a step that gets it.

## Companion sections

Each unit packet holds the ordinary attack classes of `ATTACK-CLASSES.md`, and up to 6 KB of the companion class files (for example `WEB-PROTOCOL-AND-AUTH.md` or `RESOURCE-EXHAUSTION-AND-AVAILABILITY.md`). The planner chooses them from the words and the paths of the files of the unit, with no model: at most 2 files, and from each file the core discipline, the 2 attack-class sections whose words the code uses most, and the validation rules. When the text is longer than 6 KB, the section with the lowest score leaves first. The packet says which sections it holds and why, and `plan.json` lists them for each unit (`units[].companions`). The packet also gets the blocks of `More attack classes` of a chosen file, and the `More to check` bullets of `ATTACK-CLASSES.md`, when the code uses at least 2 words of the block: at most 2 from each file, and at most 1.5 KB of the 6 KB for all of them. A unit with no signal gets no companion section. The signals are in the class files: the lines `Signals:` and `Path signals:` under the title of each companion file select the file, the line `Signals:` under the heading of each attack-class section selects the section, and the line `Signals:` under each More block selects the block. `attack-classes.cjs` reads them and says how they match; a packet gets a section without its signal line.

A unit that holds the configuration of a known framework or server (for example `superset_config.py` or a Django `settings.py`) also gets the section of that framework from `FRAMEWORK-DEFAULTS.md`: the security defaults that the reviewer checks where the configuration does not override them. The planner chooses them with no model, within the limits of `FRAMEWORK_LIMITS` in `framework-defaults.cjs`; a section marked `Kind: supplement` (a build tool such as Vite) is added after the frameworks and does not take the place of one. A diff review packet gets the companion and framework sections by the same rules, from the changed files at head. `plan.json` lists them for each unit (`units[].frameworks`). The file holds the frameworks, the `Files:` and `Imports:` lines that detect each, and the defaults; the `Candidate rules` say how to cite a default.

When the repository has `.security-audit/context.md`, or the planner gets `--org-context <file>`, each packet also gets the topics of that file whose `Signals:` words the code of the unit uses, at most 2 KB (SKILL.md, "Use the organisation context file"). `plan.json` names the file and its hash (`org_context`) and the topics of each unit (`units[].org_context`). A new or changed file makes every unit of an incremental audit stale, as a changed threat model does. `cross-unit.cjs` takes the same option, and selects topics by the words of the items of each prompt.

## What a reviewer reports

Each reviewer makes two passes over its unit. The first pass follows input from the entry points to the operations that it reaches. The second pass starts from the controls that the unit must have and looks for the control that is absent, or that one path applies and another path does not. No line of such code looks wrong, so a reader who looks only at the code that is present does not find it.

A true statement about the code is not a finding when the attacker gains nothing. The reviewer drops a candidate in these cases:

- The documentation states the behaviour and gives the duty to the caller or to the operator, and no default or documented use breaks it.
- Only the operator, the configuration, or the calling application controls the input. Configuration counts here only when the owner who deploys the code controls it (`unit-review/candidate-rules.md`).
- The attacker already gets the same result by a path that the design gives.

A candidate whose missing control is in this repository and whose deciding fact is outside it (another service, a gateway, an identity provider, a consumer) is a conditional finding: a finding with `holds_if`, the outside fact (prompt part `CONDITIONAL` of `prompt-parts.md` has the rule and the severity). The reviewers, the agents of the cross-unit pass, and the checker use it. The checker judges whether the fact is plausible and can refute the finding. The final report ranks a conditional finding with the others, marks it `conditional` with `Holds if:`, and lists its fact under the facts for the owners with the finding id.

## Second check

A second read-only agent checks the findings against the code before a person reads the report. In a full audit, check every finding (`--check-severity low`): the check catches false positives and corrects severity, and a severity that is too high is the most common error of a reviewer. The check costs one agent for each 10 findings.

The checker uses the model of the session, like every other agent. When the user can choose another model, a stronger model for the checks of the `high` and `critical` findings gives a severity that is closer to a human triager, for a few more agents. This is advice, not a step: the audit works with any one model.

Before its verdict, the checker writes five short facts for each finding: `input_controller` (who controls the input, and how much the system trusts them), `before` (what that party can already do), `gain` (what the defect adds to `before`), `blast_radius` (`other-tenants`, `other-users` of one tenant, `own` data or account, or `none`), and `preconditions`. The severity follows from the gain, the blast radius, and the preconditions, on the severity scale of `prompt-parts.md`. The verdict is one of:

- `confirmed`: the defect can be exploited now.
- `primitive`: a real weakness that an attacker cannot exploit alone. The checker gives `would_need` (the other defect or condition) and `would_give` (the result with it). The chain step looks for a way to join primitives.
- `refuted`: a control stops it, the premise is wrong, or the gain is nothing. The checker cites the line.
- `not-security`: the behaviour is real but has no security effect.
- `unclear`: a step that decides it cannot be read. The checker names the step.

The check is two more runs of the merge with the options of `Steps` step 3 above (and of the incremental audit, when the audit is one), and one agent session for each prompt between them:

1. **Write the prompts.** Add `--check-packets` to the merge command of `Steps` step 3:

   ```bash
   node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
     --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif" --check-packets "$OUT/check" --check-severity low
   ```

   The merge writes its normal output, and one prompt for each 10 findings: `$OUT/check/check-001.md`, `check-002.md`, and so on. `--check-severity` gives the lowest severity that is checked. Its default in the script is `high`; a full audit gives `low`. A prompt holds the text of `unit-review/verify.md` (`--check-instructions <file>` gives other instructions), the findings with their ids of the report, and the threat model of the repository. When no finding is to check, the merge writes no prompt and makes no directory, and the report says so.

2. **Run the checker.** Make the directory `$OUT/check-results`. Give each prompt to one agent as its whole prompt, with the tools and the limits of a reviewer. Save its final reply under the name of the prompt: `$OUT/check-results/check-001.json` (or `.txt`, or `.md`) for the prompt `check-001.md`. The prompts are independent: run them in parallel.

3. **Merge with the verdicts.** Use `--verdicts` in place of `--check-packets`, and keep each other option of step 1:

   ```bash
   node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
     --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif" --verdicts "$OUT/check-results" --check-severity low
   ```

   The report, `findings.json`, the baseline, and the SARIF file now hold the verdict, the reason, the facts, and the checker's severity for each checked finding. The ids are those of step 1. The exit status is as in step 3. When step 1 had `--check-severity`, give the same value here: an output in `$OUT/check-results` that has no prompt in this run is an error (exit status 2), so that a verdict is not lost without a message.

The rules of the check:

- It is for every finding. Each prompt holds 10.
- No verdict deletes a finding or changes the severity that the reviewer gave. The checker is a model too, and it can refute a defect that is there. Two checkers do not always agree. A primitive leaves the main list of `report.md` for the section `Primitives`. A refuted or not-security finding leaves it for the section `Refuted and not security`, with one line and the reason: read the reason before you close it. `findings.json` and the baseline keep every finding. The final report ranks the findings by the checker's severity.
- It finds no new defect.
- A reply that is missing or malformed changes no finding. The report names the prompt and gives the count of the findings without a verdict. Run that prompt again, then the merge of step 3 of the check.
- In an incremental audit, a finding that is carried over keeps the verdict of the last audit and is not checked again. A finding of a unit that is reviewed again gets a new check.
- The rules of `Safety` in [UNIT-REVIEW.md](UNIT-REVIEW.md) apply to the checker as to a reviewer.

## Incremental audit

Give the last baseline to both scripts. `BASELINE` is the path of the `baseline.json` that the last audit wrote. Use a new `OUT` directory, or remove the results of the last audit from it.

```bash
node "$SKILL_DIR/unit-review/plan-units.cjs" --repo . --out "$OUT/plan" --baseline "$BASELINE" --stale-only
node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
  --out "$OUT/report" --repo . --baseline "$BASELINE"
```

- The scope is the scope of the audit that wrote the baseline. A change to a file outside that scope makes no unit stale: diff review mode reads such a change. To change the scope, give `--scope` again (`--scope .` is the repository). The files that come into the scope are then in stale units.
- Exit status 10 of the planner with `--stale-only` means that every unit is current, and no review is necessary. Run the merge all the same. It needs no results then: it carries all findings over and writes a baseline for the new commit.
- A unit is current when the baseline holds every file of it with the same content. With `--stale-only` the planner writes packets only for the other units. The merge carries over the findings of the current units with their ids.
- A change of the threat model file makes every unit stale: the next audit reads everything again.
- The packet of a unit that is reviewed again lists the findings that the last audit had in its files. The reviewer reads the code as it is now. A finding that is still present keeps its id, and the report marks it "also in the last audit". A finding of the last audit that no reviewer reported again is listed under `Not reported again`. That list is not proof of a fix: read the change before you close an entry.
- A unit that failed is not in the baseline, so the next incremental audit reads it again.
- The report of an incremental audit holds each finding that is carried over with its whole description, marked "carried over". The leads and the reviewer notes in it are only those of the units that this audit reviewed: the baseline does not hold them. Keep the report of each audit when the leads are of use.

Without `--stale-only` the planner writes a packet for every unit and still marks which units are current. Use that for a scheduled complete audit that keeps the ids.

## Incremental audit measurements

What to expect. In our measurement on 87 repositories, the commit after the last audit was the fix of a known defect. The incremental audit read 13% of the units and used 16% to 20% of the tokens of a complete audit. The last audit had reported the defect in 69 of the repositories. After the fix, the report of the incremental audit did not state it any more in 59 of them (86%). In 8, the reviewer of the changed unit still reported a defect at that place; in the 6 cases that we read, the fix was not complete, or the reviewer described a second defect in the same code. In 2 (3%), the finding stayed in the report because it was in a unit that the commit did not change: the finding was reported in one file, and the fix was in a file of another unit. Only an audit without `--stale-only` reads such a unit again, so run one on a schedule.

In a second measurement on 45 repositories, the commit added a file with a known defect. The incremental audit read 9% of the units. It reported the defect as often as a complete audit of the repository (78% against 80%) and as the diff review of the same commit (76%). It took about 1.6 times the session time of the diff review and 12% of that of the complete audit, and it gave more findings (4.0 against 2.4), because the reviewer of a unit reports on the whole unit and not only on the change. These numbers come from the stored replies of complete audits: the packets of the units had the same bytes.

## Final report

Run the final report after round 1 of the cross-unit pass, and again after each later pass: a session that ends early then leaves a report, which names the steps that did not run. In a session without a user, run only the passes that `advise.cjs` listed. `node "$SKILL_DIR/unit-review/final-report.cjs" --out "$OUT"` joins the reports of every step into `$OUT/FINAL-REPORT.md`, names a step whose script wrote no prompt as run with nothing to do, and keeps one finding for each defect (`sameDefect`, as in `Second unit pass` in [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md)). It has four sections: the findings (confirmed, unclear, or not checked; a conditional finding is marked), ranked by the severity of the second check when there is one; the primitives, with what each would need and would give; the facts for the owners; and the findings that the second check refuted or found not to be security defects, one line each with the reason. The header counts each, and names the gaps, also the code that the checkout does not hold (plan.json `checkout`: a sparse checkout, Git LFS pointer files). A shallow clone is a note, not a gap: only the history lens reads the history. Give the user that file. Exit status 3: the report names gaps. For a second full audit, `--also` merges its directory into this report (`Repeated runs` in [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md)).

## Use of the baseline in diff review mode

Give the baseline to the packet builder of diff review mode:

```bash
node "$SKILL_DIR/diff-review/build-packet.cjs" --base "$TARGET_REF" --head HEAD \
  --baseline "$BASELINE" --out "$OUT/review-packet.md" --meta "$OUT/review-meta.json"
```

`TARGET_REF` is the branch or commit that the change merges into ([DIFF-REVIEW.md](DIFF-REVIEW.md) gives the steps). The packet then lists the findings of the audit in the files of the change under `Known findings`. When the audit did not read a file that the change edits (the file is outside the scope of the audit, or its unit failed), no finding is known for that file, and the comment of the gate says how many such files the change has. The reviewer does not report a candidate with the same root cause again: it names the id in the `known` list of its reply. It reports the finding when the change makes the defect worse. The gate accepts an id only when the packet listed it, shows the accepted ids in a closed section of the comment, and never blocks on them.

The comment of the gate names each known finding that the reviewer saw again: its id, place, severity, and title. Give the baseline to diff review only where each person who can read the merge request is allowed to read the open findings of those files.

A baseline is not necessary, and an old one is safe to use. When the pipeline cannot get the file, it runs the builder without `--baseline`: the review runs the same way and can report a defect that was there before the change. The builder finds the entries of the baseline by the paths of the changed files. It does not compare commits, so a baseline that is older than the base of the change still gives its findings. A defect that came into the target branch after that audit is not known, and a line number of an entry can be different at head.

The baseline is input data for both modes. The scripts limit and escape its text, and the reviewer instructions say that the code decides, not the entry.

## The threat model

The planner puts the repository's threat model file into each packet. When the file is long, a surface that no file of the unit matches is shown as its heading and `paths:` entry only. The reviewer follows it as strong guidance with the same two exceptions as in diff review mode: a statement that the code contradicts, and a defect that is serious enough. Without a threat model the review still runs, and each finding names the attacker that its reviewer assumed (the `attacker` field).

## Detail Files

- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW.md` — the main document: quick start, steps, second check, incremental audit, safety, limits. Open with `muse.read` first; it says when to open each file below.
- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW-PASSES.md` — passes and repeated coverage, with commands. Open with `muse.read` before running a pass.
- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW-AGENT-SESSION.md` — failure table and driving the audit in an agent session. Open with `muse.read` before starting subagents.
- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW-REFERENCE.md` — parts, full steps, packet contents, second check, incremental audit, final report, baseline and threat model. Open with `muse.read` when the main document points to it.
