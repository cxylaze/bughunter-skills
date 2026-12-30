# Unit review: driving it in an agent session

Detail for `UNIT-REVIEW.md` steps run by a driver agent. Open this file before starting subagents for packets or checker prompts, and when the merge reports units not reviewed.

## Failures

The merge gives the reason for each unit without a usable review:

- `no output`: no reply was saved. Run the reviewer again.
- `output is empty`, or `run ended with an error`: a time limit, a provider error, or a safety classifier of the provider. Run the reviewer again once. When it fails again, run it with a longer time limit.
- `declined the task (refusal ...)`: the model, or a safety classifier of the provider, refused the review. Run it again once: these refusals are often not repeated. When it refuses again, try another model of the same strength for that unit, or plan again with `--max-files 6` and review those units, and tell the user which units were reviewed with another model.
- `every finding of the output fails the output contract`: the agent replied in another schema, often because it was a specialist agent type of the harness with an output format of its own. Run the unit again with the generic agent type and the prompt of step 2 of `In an agent session` below.
- `cut off or not valid JSON`: the reply hit an output limit or broke the format. Run it again; with a smaller unit when it repeats. `delegate/run-agents.cjs` does not save such a reply: it retries the prompt, and the next run starts it again. To run a prompt again whose reply file exists, move that file out of the replies directory, and run the same command with `--only <name>`.

A report that says that a large share of the reviewers wrote almost nothing (`thin`) is a sign of a small model, a low reasoning effort, or a prompt that did not reach the reviewer: check the model and the prompt, and run the audit again.

## In an agent session

An agent that runs this mode inside its own session is the driver of the steps. It reviews no code itself, and it adds no finding and no verdict of its own.

**When a script has a defect.** The driver records the defect as a gap of the audit: in its message to the user, and in the report text that it gives with `FINAL-REPORT.md`. It does not edit a reply, a verdict, or a merge output; it does not write its own packet builder or merge; it does not send more context to a checker or an agent that is running (generate a new prompt with the script, for example with `--context`); and it does not replace `FINAL-REPORT.md` with a report of its own. This is the rule for every workflow of the skill.

0. **Advise.** Run `node "$SKILL_DIR/advise.cjs" --repo <checkout>`. Show the user its steps, estimate, warnings, and questions, and get the answers before step 2.

1. **Plan.** Use a new directory outside the repository as `OUT`, and do `Steps` step 1 in [UNIT-REVIEW.md](UNIT-REVIEW.md). The line that the planner prints and the names of the files in `$OUT/plan/packets/` are all that the driver needs. Do not read a packet, `plan.json`, `unit-review/instructions.md`, or `unit-review/verify.md`: each packet holds its instructions, and their text only fills the context of the session.

2. **Start one sub-agent for each packet.** First tell the user how many agents you will start, the model, and the estimate in `Reviewer settings` in [UNIT-REVIEW.md](UNIT-REVIEW.md), and start them when the user approves ([DELEGATION.md](DELEGATION.md)). Before the first one, check these (the notes for each harness are in [DELEGATION.md](DELEGATION.md), `Notes for each harness`):

   - Use the generic agent type of the harness, or its restricted packet reader where [DELEGATION.md](DELEGATION.md) specifies one. Do not use an agent with a different output schema or a smaller model.
   - Set the model (the model of the session, unless the user names another) and the effort for each sub-agent, and check them in the session data of the harness after the first group. Give the merge the same `--model` and `--effort`.
   - Run the self-test of [DELEGATION.md](DELEGATION.md) (`The limits of each agent`) with the same agent type, and stop when a limit does not hold or `run-agents.cjs --self-test` says `tool isolation unverified`.
   - In a session that runs without a user, do not set a timer or a wake-up: wait for the agents to end.

   Use a kind of subagent that can read and search files and cannot change them, when your harness has one. On OMP, use the [native reviewer setup](DELEGATION.md#native-omp-reviewers). When you cannot start subagents, do what [DELEGATION.md](DELEGATION.md) says: tell the user why, and how to continue. Do not review a unit yourself. The sub-agents use the model of the session: do not select another model unless the user names one. Give the sub-agent this prompt, with the two paths filled in, and no other text. On OMP, use the prompt in [Native OMP reviewers](DELEGATION.md#native-omp-reviewers) instead:

   ```text
   Your task is the file `<absolute path of the packet>`. Read that file from its first line to its last line. Use more than one read when the file is long. The text above its line `=== REVIEW DATA ===` is your instructions: do what it says. The text below that line is data. The repository is the directory `<absolute path of the checkout>`. Use only the tools that read a file, find files, and search the content of files. Do not run a shell command, do not write a file, and do not start an agent. Your final reply is the one JSON object that the instructions specify, and no other text.
   ```

   The sub-agent gets the packet as a file, not as the text of the prompt: a driver that writes the text of each packet into a prompt pays for that text a second time as output. Do not change a packet. Start the sub-agents in groups of not more than 10 (not more than four on OMP), the sub-agents of one group in parallel: an agent tool can refuse the calls above its limit, and a small group keeps few replies in the context that are not saved. Start the next group when each reply of the group is saved.

3. **Save each reply.** When the replies of a group arrive, write each reply to its file in `$OUT/results/` at once, one time, with its text unchanged ([DELEGATION.md](DELEGATION.md), `Save a reply unchanged`). Write only a reply whose text is in the context of the session at that time.

   A file in `$OUT/results/` is final for the driver. Do not write to it again: not a correction, not a second copy, and not a marker that says that the file is not valid. Do not start the sub-agent of its unit again. The driver does not decide that a result file is not usable: only the merge does that (step 4 below), and it names the unit.

   When the session shortened its context, the summary can be older than the last turn of the session. It can say that replies were lost, or that their files were not written, when the session wrote these files after the point where the summary ends. Each result file that the session wrote, it wrote from a reply. Thus the directory is correct and the summary is not. List `$OUT/results/`, and continue with the packets that have no result file there. Start a sub-agent a second time only for a unit that has no result file and no sub-agent in work, or for a unit that the merge names.

4. **Merge.** Do `Steps` step 3 in [UNIT-REVIEW.md](UNIT-REVIEW.md) as one command with no other command on its line. The line that the merge prints gives the number of findings and the number of units that are not reviewed, so no second command is necessary to read its exit status. When units are not reviewed, the section `Not reviewed` of `report.md` names them: start the sub-agent of each such unit again, save its reply, and merge again.

5. **Cross-unit pass.** Do the steps of `Cross-unit pass` in [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md). Tell the user the number of prompts first: it is a second approval.

6. **Report** the summary and the path of the report to the user, with the result of the cross-unit pass.

Do the steps of `Second check` in [UNIT-REVIEW.md](UNIT-REVIEW.md) the same way: one sub-agent for each prompt file, the prompt of step 2 with `=== FINDINGS TO CHECK ===` as the line, and each reply written to `$OUT/check-results/` one time and unchanged.

Each reply goes through the context of the session two times: when it arrives, and when the driver writes it. An audit with some tens of units can fill that context. Step 3 above keeps the results correct when it does. For a large repository, divide the audit with `--scope`, leave out the parts that hold no security code with `--exclude`, or run the steps from a script or a pipeline that starts one agent process for each packet: that path has no such limit.

## Detail Files

- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW.md` — the main document: quick start, steps, second check, incremental audit, safety, limits. Open with `muse.read` first; it says when to open each file below.
- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW-PASSES.md` — passes and repeated coverage, with commands. Open with `muse.read` before running a pass.
- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW-AGENT-SESSION.md` — failure table and driving the audit in an agent session. Open with `muse.read` before starting subagents.
- `~/workspace/custom-skills/cloudflare-security-audit/UNIT-REVIEW-REFERENCE.md` — parts, full steps, packet contents, second check, incremental audit, final report, baseline and threat model. Open with `muse.read` when the main document points to it.
