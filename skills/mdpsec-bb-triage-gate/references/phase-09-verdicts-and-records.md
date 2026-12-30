# Phase 9 detail: verdicts, decision record, final output

Open from `phase-09-triage-gate.md` when recording the verdict. Write
`P09-TRIAGE-GATE.md` for every verdict. On a rerun, update
`archive/P09-TRIAGE-GATE.md` in place when it already exists instead of
creating a colliding root copy. The submit-ready helper writes
`P09-SUBMIT-READY.json` after validation.

## PASS

Use only when the bug reproduces live, production-realistic attacker delivery
and the full attacker path are proven, behavior is security-relevant rather
than fully intended, the highest independently proven impact is not pure
DoS, the corrected report matches the exact proof, and every applicable
researcher submission floor passes. Non-SSRF findings require final Medium,
High, or Critical plus any applicable session-swap, read-only-disclosure,
and credential-authority floor. SSRF findings require final High or Critical.

Actions:

1. Correct report, manual, platform classification, severity, title, impact,
   snippets, and folder prefix.
2. Remove `BLOCKED.md` only when its first heading shows a prior P09 gate
   created it. Preserve unrelated blockers.
3. Prepare portable researcher accounts, restore the verification baseline,
   and write the full private reproduction runbook.
4. Capture and validate the complete final screenshot set; no placeholders.
5. Normalize the archive layout and scan public artifacts for password or
   researcher-infrastructure secret leakage.
6. Finalize the decision record with fresh evidence, corrections, account
   readiness, baseline state, runbook, screenshot plan, and exact destination.
7. Run the deterministic ready-queue helper while the finding remains blue;
   it moves the whole finding out of `dig/` and writes purple only after
   success.
8. Continue to Final output below.

Before step 7, call the managed PoC promote endpoint for every finding. Pass
every declared deployment, or `"deployment_keys":[]` when `required:false`.
If promotion, ownership check, or semantic health fails, use
`NEEDS-EVIDENCE`. Do not PASS a required PoC still marked `temporary`,
`suspended`, unhealthy, or unowned. Promotion removes temporary expiry and
keeps the deployment online until report archive, delete, explicit close,
self-duplicate, or terminal platform state. The promote endpoint also
releases every finding deployment omitted from the final `POC-RUNTIME.json`;
verify its `superseded_cleanup_requested` result. The final manifest is
authoritative; do not leave intermediate or superseded PoCs online.

## REJECTED

Use only when fresh evidence proves one of these:

- Core behavior no longer reproduces after safe retries and command
  correction.
- A required attacker prerequisite has no proven public or normal-account
  acquisition path.
- Behavior is fully intended business behavior with no meaningful excess
  exposure or unauthorized boundary.
- The asset or demonstrated action is out of scope.
- The claim is technically false, a control disproves it, or impact is only
  theoretical hardening.
- Honest final severity is Low or Informational, below the Medium floor.
- The finding is SSRF whose honest final severity is Medium, Low, or
  Informational, below the High SSRF floor.
- Login CSRF or attacker-account session swap has no demonstrated
  Medium-or-higher induced consequence.
- Read-only exposure contains only low-sensitivity or public-adjacent
  information with no material confidentiality or concrete attacker value.
- A live credential's safely established authority remains below Medium.
- Complete external attacker delivery depends on harness-only actions,
  speculative acquisition, or a contrived production-unrealistic victim
  sequence.
- Self-only state or business-control change has no demonstrated downstream
  trust consumer or unauthorized consequence meeting the floor.
- Highest independently proven impact is pure denial of service or
  availability degradation, excluded regardless of technical severity.

Actions:

1. Write the decision record.
2. Write `DISPROVED.md` starting with `# P09 triage rejected`, including
   fresh requests, controls, exact failed primitive, business-intent
   analysis, and severity conclusion.
3. Set red and move the whole finding beneath `NA-DISPROVED/`:

```bash
VERSION_NAME="$(basename "$PWD")"
FIND_DIR="$(dirname "$PWD")"
FINDING_NAME="$(basename "$FIND_DIR")"
DIG_ROOT="$YOUR_DIG_ROOT"
NA_ROOT="$DIG_ROOT/NA-DISPROVED"
DEST="$NA_ROOT/$FINDING_NAME"
mkdir -p "$NA_ROOT"
test ! -e "$DEST" || { printf orange > "$FIND_DIR/.dscolor"; echo "P09_REJECTION_COLLISION: $DEST"; exit 42; }
printf red > "$FIND_DIR/.dscolor"
cd "$DIG_ROOT"
mv "$FIND_DIR" "$DEST"
cd "$DEST/$VERSION_NAME"
```

On `P09_REJECTION_COLLISION`, do not overwrite or merge. Change the
operational verdict to `NEEDS-EVIDENCE`, preserve the triage rejection
conclusion in the decision record, write the collision in `BLOCKED.md`, leave
the finding in place and orange, then continue to Final output.

4. Continue to Final output.

Release every PoC deployment bound only to the rejected finding. Cleanup is
durable and asynchronous; do not issue manual `pkill`, run untracked
runtime-removal commands, or delete unknown hosted-runtime files.

## NEEDS-EVIDENCE

Use only when live judgment cannot complete because one concrete recoverable
external fact is unavailable, such as a persistent WAF block after required
retries, a dead test account with no self-registration route, a
payment/KYC/hardware wall, scope ambiguity, or unavailable business-intent
evidence. The missing fact must be recoverable by a researcher-executable
action. A condition requiring the vendor or program owner to act (confirm
intent, authorize a replay, answer a question) is never a valid pass
condition: the submission itself is that question. When saved bounded
evidence already proves the claim and only vendor confirmation is
outstanding, state the open question plainly in the report and decide `PASS`
or `REJECTED` on the honest floor.

Do not use this for missing attacker delivery that the report merely
speculates; that is `REJECTED`.

Actions:

1. Write the decision record.
2. Write `BLOCKED.md` starting with `# P09 triage needs evidence`. Name the
   exact blocker, recovery attempts, and pass condition.
3. Keep the finding in the active dig root and write `orange` to `.dscolor`.
4. Continue to Final output.

Suspend the finding PoC runtime unless the concrete blocker requires it
online. Preserve source and the managed deployment manifest for explicit
retry.

## Decision record format

```markdown
# P09 Independent Live Triage Gate

Verdict: PASS | REJECTED | NEEDS-EVIDENCE

## Decision

<short strict explanation>

## Submission Policy

- Highest proven impact: <confidentiality, integrity, authorization, account compromise, pure DoS, other>
- Pure DoS exclusion: APPLIES | DOES NOT APPLY
- Applicable researcher-value checks: <SSRF | SESSION SWAP | READ-ONLY DISCLOSURE | CREDENTIAL AUTHORITY | NONE>
- Researcher-value floor: PASS | REJECTED | BLOCKED
- Decision basis: <short exact reason>

## Fresh Reproduction

- Tested at: <UTC>
- Starting state: <exact attacker state>
- Exact proof result: <status, response, count, state change>
- Control result: <status and contrast>
- Fresh evidence: <paths>

## Prerequisite Ledger

| Prerequisite | Required by step | Attacker acquisition proof | Verdict |
|---|---|---|---|
| ... | ... | evidence reference, or MISSING | PROVEN / UNPROVEN |

## Attacker Delivery Analysis

- Attacker delivery: <shortest complete external-attacker-to-impact sequence>
- Victim interactions: <every click, navigation, import, approval, login, entry, or NONE>
- Required retained state: <cookies, cache, SPA state, timing, navigation state, or NONE>
- Harness-only actions: <DevTools/CDP/direct RPC/copied victim value/researcher setup, or NONE>
- Production-realistic delivery: PASS | FAIL | BLOCKED

## Business Intent Analysis

- Classification: SECURITY BUG | INTENDED BUT OVEREXPOSED | BUSINESS DECISION / INTENDED | UNCLEAR
- Research result: DOCUMENTED AND MATCHES | DOCUMENTED BUT EXCEEDED | CONTRADICTED BY FIRST-PARTY MATERIAL | NOT DOCUMENTED | RESEARCH BLOCKED OR CONFLICTING
- Research performed: <queries and official surfaces checked>
- Authoritative sources: <URL, page title, access date, material statement, and what it establishes; NONE only after bounded research>
- Public purpose: <purpose>
- Intended boundary: <actor/role, records and fields, audience, object state, tenant or plan, consent, and scale>
- Live behavior comparison: <MATCHES | EXCEEDS | CONTRADICTS | UNRESOLVED, with exact difference>
- Proven excess or unauthorized boundary: <difference>

## Vulnerability Classification and Severity

- Classification system: {{classification_name}}
- Previous classification: <value>
- Final classification: <exact platform catalog entry>
- VRT priority: <P1-P5 or null for Bugcrowd; N/A for HackerOne>
- VRT match: <exact or closest-honest for Bugcrowd; N/A for HackerOne>
- Previous severity: <value>
- Final severity: <value>
- Severity basis: <for Bugcrowd priority:null, concrete proven impact rationale; otherwise VRT priority or HackerOne impact rationale>
- Why severity above is unsupported: <reason>
- Why severity below is insufficient: <reason>
- Final finding folder: <name>
- SSRF final technical severity: <Critical | High | Medium | Low | Informational | NOT SSRF>
- SSRF researcher submission floor: PASS | REJECTED | NOT SSRF
- SSRF floor basis: <exact proven impact and why it does or does not reach High, or NOT SSRF>
- Session-swap shape: YES | NO
- Victim account compromised: YES | NO | NOT APPLICABLE
- Proven induced consequence: <exact result or NOT APPLICABLE>
- Session-swap researcher floor: PASS | REJECTED | NOT APPLICABLE
- Read-only disclosure: YES | NO
- Material sensitivity: <fields, audience, scale, aggregation, and attacker use, or NOT APPLICABLE>
- Read-only researcher floor: PASS | REJECTED | NOT APPLICABLE
- Credential liveness: CONFIRMED | INVALID | BLOCKED | NOT A CREDENTIAL
- Credential authority: <exact safely established permissions and restrictions, or NOT A CREDENTIAL>
- Credential authority floor: PASS | REJECTED | BLOCKED | NOT A CREDENTIAL
- Self-only state: YES | NO
- Downstream trust consumer: <system and evidence, NONE, or NOT APPLICABLE>
- Concrete self-only consequence: <exact result, NONE, or NOT APPLICABLE>

## Corrections Applied

- <exact report/manual/folder changes, or None>

## Submit-Ready Proof Package

- Capture owner: P09
- Capture environment: SERVER
- Fastest proof: <exact one-action command, or NONE AVAILABLE plus shortest path>
- Prerequisites block: PASS | FAIL
- Required proof surface: <desktop Chrome, DevTools, terminal, Android device, mixed>
- Accounts ready: PASS | FAIL | NOT REQUIRED
- Runtime input provenance: PASS | FAIL
- Screenshots: COMPLETE | FAIL
- Screenshot count: <integer>
- Screenshot count exception: <required only for 7-10 genuinely multi-stage screenshots; omit this entire line for 1-6>
- Screenshot data minimization: PASS | FAIL, with exact exposure reason
- Runbook: `archive/REPRO-RUNBOOK.md` | NOT CREATED
- Semantic status: `SUBMIT-READY` | NOT APPLICABLE
- Destination: `SUBMIT-READY` | NOT APPLICABLE

## Gate Analysis

1. Scope: PASS/FAIL
2. Live reproduction: PASS/FAIL/BLOCKED
3. Public attacker reachability and production-realistic delivery: PASS/FAIL/BLOCKED
4. Security boundary and business intent: PASS/FAIL/UNCLEAR
5. Concrete impact: PASS/FAIL
6. Platform classification and severity: PASS/FAIL
7. Final snippet reproducibility: PASS/FAIL
8. Portable accounts and credentials: PASS/FAIL/NOT REQUIRED
9. Runtime input provenance: PASS/FAIL
10. Complete genuine screenshot set with zero placeholders and count within policy: PASS/FAIL/NOT REQUIRED
11. Triage-replicability checks (Stage 5 items 1 to 15): PASS/FAIL
12. Private capture runbook: PASS/FAIL

## Required Next Action

None | <one exact external action>
```

## Final output

Before the dispatcher completion hook, for every verdict, run finding-scoped
browser cleanup:

```bash
sudo -u "$YOUR_BROWSER_USER" $YOUR_BROWSER_PROFILE_COMMAND release-prefix "$LEASE_PREFIX"
```

This cleanup is finding-scoped; the runner repeats it after worker completion
as a crash-safe fallback.

Then register this finding's terminal verdict. The backend stores each P09
result silently and sends one conditional orchestrator summary only after
every worker in this P09 fan-out converges; P08 sends none. All-rejected or
empty fan-outs stay silent; any valid or blocked result appears in the
summary. Replace placeholders with final post-move values and keep the title
short. For PASS use `result: valid` and `action: none` unless the researcher
must do something. For REJECTED use `result: rejected` and a concise
rejection reason in `action`. For NEEDS-EVIDENCE use `result: blocked` and
the exact required external action. Do not include angle counts, evidence
counts, or full proof details.

```bash
NOTIFY_JSON=$(jq -nc \
  --arg platform '{{platform}}' --arg handle '{{handle}}' --arg target '{{target_norm}}' \
  --arg finding '<exact final finding folder name>' --arg result '<valid|rejected|blocked>' \
  --arg severity '<FINAL-SEVERITY>' --arg title '<short report title>' \
  --arg action '<none, concise rejection reason, or exact required action>' \
  --arg run_id "${YOUR_RUN_ID:-}" --arg cycle_id "${YOUR_CYCLE_RUN_ID:-}" \
  --arg token "${YOUR_CALLBACK_TOKEN:-}" '
  {platform:$platform,handle:$handle,target_norm:$target,phase:"phase-09-triage-gate",kind:"report-done",finding:$finding,result:$result,severity:$severity,title:$title,action:$action}
  + (if ($run_id != "" and $cycle_id != "" and $token != "") then
      {hunt_run_id:$run_id,cycle_run_id:$cycle_id,callback_token:$token}
    else {} end)')
NOTIFY_RESPONSE=$(curl --fail-with-body -sS -X POST \
  "$YOUR_NOTIFICATION_ENDPOINT" \
  -H 'content-type: application/json' -d "$NOTIFY_JSON")
jq -e '.ok == true and .deferred == true' <<<"$NOTIFY_RESPONSE" >/dev/null
```

The notification command must exit successfully and validate `deferred:true`.
If it fails, do not run the dispatcher completion hook; correct the
notification identity or verdict and retry the notification once.

For Bugcrowd PASS with P1–P5, `<FINAL-SEVERITY>` is copied from the validated
VRT mapping; for `priority: null`, copy the gate's evidence-based final
severity. In both cases callback, report, folder prefix, gate record, and
orchestration metadata must match exactly.

The dispatcher appends the report-specific completion hook below this prompt.
After all filesystem changes, validations, cleanup, and terminal notification
finish, run that hook exactly once. It schedules closure of this worker only.
Do not call it before the verdict is final or send the notification more than
once. If the completion hook is absent, do not guess a session name or kill
another session.

Print one line, immediately after the successful completion-hook call, then
stop:

```text
P09 LIVE GATE: <final finding folder> | <VERDICT> | <FINAL-CLASSIFICATION> | <FINAL-SEVERITY> | status=<SUBMIT-READY|REJECTED|NEEDS-EVIDENCE> | destination=<SUBMIT-READY|NA-DISPROVED|dig> | screenshots=<complete|none> | fastest-proof=<one-action|shortest-path> | <short reason> | colour=<purple|red|orange>
```

The backend closes the worker after a short grace period. A report in the
ready queue is complete and needs no later screenshot or video work.
