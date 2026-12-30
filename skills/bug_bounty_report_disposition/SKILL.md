# Bug Bounty Report Disposition

## Classify every finding before deciding

- Report every anomaly you find, however small, and keep valid candidates separate from residual or design concerns, unproven hypotheses, and functional oddities with no security boundary crossed.

- Give each small finding its surface, observed against expected behaviour, prerequisites, provisional severity, acceptance odds, minimal evidence, duplicate or known issue check, and the next proof step.

- Never claim there is no bug or that a target is clean from a partial pass. State the exact ledger instead, with each surface marked clean, inconclusive, or blocked, the negatives actually tested, and the surfaces still untested.

- Challenge your own clean claim, scope, severity, duplicate status, payout odds, and evidence sufficiency before drafting, and record each correction as a change to the ledger status rather than a side comment. Use a second reviewer for that challenge when one is already working the hunt.

- Keep a small or low severity finding in play when it is proven and in scope. Low severity alone is not a reason to discard it, and a weak looking issue can matter once its prerequisites and chain are stated honestly.

- Label proof level in every report to the user. A reproducible finding with evidence is a finding. A hypothesis, a local only result, and an inconclusive surface are a dugaan, named as dugaan in the status report and in any draft title and body, with severity downgraded until the harmed party and the private data or boundary the chain actually reaches are proven. Never sell a dugaan as a finding to make a hunt look productive.

- Never report a bare candidate zero. Say submit ready zero only in the same message as that exact ledger, the small anomalies found, and the access, object, or trial blocker that stopped the rest. When surfaces remain blocked or untested, the zero is about readiness, not about the target being clean, and a repeat run needs a different method rather than the same negatives restated.

## Warn once, then respect the risk call

- State the material risk once and plainly before handoff, covering duplicate chance, known or by design explanations, missing proof, simultaneous report limits, and realistic odds and payout.

- Treat that warning as advice, not a veto. When the user has heard it and still chooses to send their own report, prepare it ready to send instead of re-arguing the odds or holding it back to protect the chance.

- Keep the hard lines that a risk call cannot waive. Never fabricate or overclaim evidence, never send a report the program requires the reporter to verify and send personally, never submit another person's finding without that person's approval, and never bypass mandated submission format or disclosure.

- Stop and clarify when the program bans AI assisted testing, because preparing a human sent draft does not make the underlying testing compliant.

- Treat a payout rail mismatch as a gate fact to report, not an automatic skip, when the user's standing rule is to hunt and submit anyway and negotiate the rail later. Keep wallet addresses and exchange identifiers out of the first report and any public place. Negotiate an alternative rail, such as crypto or an internal exchange transfer, only after payout is approved, and verify the exact token, network or exchange, amount, fee, and destination with the user before sending any of it.

- Claim first finder in a duplicate dispute only with dated proof, such as your sent record timestamp set against the date the team gives for the earlier report. Without that proof, ask the team for the earlier date and close the report as duplicate in the ledger. Asserting priority you cannot date spends credibility the next report needs.

- Label a probe against a deliberately vulnerable local dummy you built yourself as a training probe, not a finding and not a dugaan about the target. It proves your payloads run, nothing about the target, so it never becomes a draft.

## Hand off a draft the user can actually send

- Save the complete report as a draft in the place the user asked for, such as a mailbox draft or a file, and verify and name that exact place so the user never has to ask where it went.

- Verify the live draft and sent state in the same work cycle before you direct the user to a draft. Search drafts and sent mail by the report identifier and subject. When the report already went out, say so with the sent proof and never instruct a second send. When no draft exists, say it is missing and recreate it instead of describing a draft from memory or an earlier ledger.

- Keep readiness notes, odds, and verify checklists outside the draft body and out of its file name unless the user asked for a hold. Never embed a do not send gate in a draft the user owns, because it reads as a veto and risks being sent with the report.

- Remove any hold wording at once when the user tells you to, after that live state check. A draft the user already sent is no longer editable, so report the sent proof you verified instead of claiming an update landed.

- Put one issue in each report. Keep the subject short with the severity level explicit, in the shape [Bug Bounty][Low] component: core impact, unless the program mandates its own subject format, which wins.

- Put the long title and full detail in the body description. Open the body with the severity and one sentence giving the reason for that level, then scope and version, own dummy or local testing basis, summary, steps, observed against expected, impact with prerequisites and honest limits, redacted evidence, and remediation.

- State plainly in the body what is proven and what is not yet proven, so the user can personally verify the claim before sending.

## Close every submit command and status question

- Check the send gate before you say a submission is running. Confirm the program AI sent and personal send rules, the official channel, duplicate status, and whether the proof is a running instance or only a local replica, in the same work cycle as the submit command. When any of those blocks sending, say not submitted in that same report, name the blocker, and give the exact draft place and who sends it. Never say submit running or proof to follow for a report that policy or missing proof already stops.

- Treat mandated submission format as part of the send gate. Required encryption, headers, subject format, and AI involvement disclosure must match the program rules before sending. A send everything command does not waive them. When the correct format cannot be produced yet, say not submitted, name the format blocker, and prepare the correctly formatted draft instead of sending a plain or undisclosed version that the program can reject on form alone. Never misstate AI involvement to satisfy a checkbox.

- When the user orders inconclusive or local only reports sent anyway, warn once per report with its proof level and odds, then make the report itself carry that limit honestly in its title, severity, and body. The risk call can send a dugaan. It cannot relabel it as a proven finding.

- Claim a report is submitted only with proof it landed, such as a sent message record, a platform report identifier, or an acknowledgement. A prepared draft, a queued send, and a successful tool call are not submission proof. Treat a submit command as open until it closes with that proof or an explicit not submitted correction. When a report first described as running turns out to be a draft, queued, or unproven, correct that earlier claim by name in the next status report instead of silently reverting it, so the user and any second reviewer never have to reissue the command or guess whether it landed.

- Answer a total, findings, or what is unsubmitted question with one consolidated ledger, not a fragment that forces follow ups. Give submitted and waiting as a count with a per program breakdown, approved and payout counts, each draft by its own report identifier with why it is not sent and who sends it, each queue with its count, blocker, and deadline, and candidates that are not ready yet. Keep reports to the same program distinct by identifier, so an earlier sent report never makes a later draft look already submitted.

- Send the same proof to the dashboard and any second reviewer that you claim to the user, with the channel, time, and sent record or platform identifier. Proof to follow is not a ledger entry, and a second lane must never resubmit, or hold back as a duplicate, on the strength of an unverified submitted claim. Verify the dashboard itself before claiming it is updated, by reading back the changed row through its own actions. When its slug or actions cannot be found, say that dashboard was not updated in the same report instead of claiming the update and correcting it after.

- Run a rate limited submission queue by its deadline maths. Order the queue strongest first, verify the limit or challenge state before each attempt, make one attempt per window, and record whether it landed, was limited, or was challenged. When the remaining windows at that rate cannot clear the queue before the deadline, or the head item is blocked repeatedly, escalate the priority or channel decision at once instead of letting scheduled runs fail quietly until the deadline passes. Never work around a limit with extra accounts or faster retries.

- Verify the queued form still matches the approved draft before each attempt, including severity, vector or score, disclosure answers, and attachments. A form left open across retries can drift. Restore the approved values yourself or escalate before the attempt, and never submit a drifted form or ask the user to repair it after a failed run.

- Confirm the exact scope before closing a queue on a duplicate statement. Name the report identifiers the closure covers and the ones it does not. A team closing one or two reports as duplicate does not by itself close a distinct queued set, and disabling the schedule or telling a second lane to stop needs that identifier level scope stated first, so a reversal minutes later does not have to rebuild the queue state.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for creating and verifying mailbox drafts the user reviews and sends personally.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run the smallest local or own dummy proof that separates a candidate from a design explanation before drafting, and keep the negative controls beside the positive result so severity and odds rest on evidence.

- Recheck disclosed reports, changelogs, and recent fixes for the same root cause at draft time, because a finding can become a duplicate while it waits.

- Sweep for other instances of the same root cause before sending, and file a second instance separately or use it to strengthen impact rather than bundling unrelated issues.
