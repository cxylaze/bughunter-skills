# Phase 2 detail — phase-02-stage-c-recording-finish.md

Stage C chaining and scale pass, UNAUTH lane, recording findings, stop condition, prohibitions, and the finish-gate script.

Detail for `phase-02-sweep.md`, subordinate to the local safety override in `../SKILL.md` and standing user/system rules. Where anything here conflicts with that override, the override wins.

---

## Stage C: chain, after coverage

Run this once Stage A and Stage B have verdicts recorded. It is the last thing you do before close-out, and it is not optional.

Setup (`phase-02-setup-and-inputs.md`) already removed any stale completion record. Do not recreate it until every Stage C check below is finished.

Individual verdicts are the deliverable, but the highest-severity findings in this corpus were combinations, not single classes. A stored XSS plus a wildcard CORS read is an account takeover. A price-manipulation medium became a high once it was shown to scale. Nothing downstream does this for you: each goal cycle starts cold and sees one angle at a time, so a chain that spans two of your findings is invisible to all of them.

**Input:** everything you produced. `reports/`, every `hunt/` angle file including the `PARTIAL` ones, `raw/leads.jsonl`, and every `test` event with `result: confirmed` or `partial`.

```bash
grep -l 'CONFIRMED\|PARTIAL' hunt/phase-*.md
jq -r 'select(.status=="confirmed" or .status=="partial") | "\(.class) \(.url)"' raw/leads.jsonl 2>/dev/null
ls reports/
```

**Ask of every pair:** does A give the precondition B needs?

Shapes that have paid here:

| Chain | Becomes |
|---|---|
| Upload / stored content + permissive origin or CORS read | account takeover |
| SSRF + open redirect or DNS rebind | cloud metadata, internal service reach |
| Info disclosure (IDs, emails, tenant list) + IDOR | mass extraction rather than one record |
| Auth bypass + IDOR | unauthenticated mass PII |
| Secret in a bundle + an API that accepts it | privileged access with no account |
| Several individually-minor OAuth defects: wildcard `redirect_uri`, no `state`, code reuse, unbound `redirect_uri` | cross-subdomain code theft, ATO |
| A logic flaw + absence of a rate limit or cap | the same flaw at scale, which is usually the severity jump |
| Second-order: a value planted in one surface that executes in another | stored impact from a reflected-looking bug |

**Also do the scale pass, last.** For each confirmed medium, ask what makes it a high: can it be repeated, does it reach other tenants, does it touch money or PII in bulk, or can victim interaction be removed. This is hypothesis-driven escalation, not a generic rate-limit sweep.

Apply these limits:

- If no confirmed flaw depends on scale, record `not applicable` and send no rate-test traffic.
- Use test-owned objects and minimum proof. Never enumerate real IDs or collect third-party data.
- For identity-sensitive endpoints, use B only in a dual lane and follow the three-attempt ceiling from the disruptive tail. In a single or unauth lane, do not run credential, OTP, MFA, reset, or lockout throughput checks.
- For a non-authenticated or reversible own-resource flaw, use no more than five repeat requests. Stop sooner on any availability signal.
- Do not rotate IPs, accounts, sessions, paths, GraphQL aliases, batches, or custom headers to bypass a counter. A bypass technique is tested only when it is itself the confirmed root cause and the bounded proof stays non-destructive.
- Losing B or seeing a throttle ends the scale pass. Record the limit or partial result and continue to close-out without waiting.

**Recording:**
- Same root cause pushed further → edit the existing report. Bump severity, add an `## Escalation` section, and add `Escalation of: reports/<file>.md` to the angle file.
- Genuinely new root cause created by the combination → new report, and reference both parents.
- Chain tried and it does not hold → write it in the angle file as `DEAD`. A disproved chain is as useful as a disproved class.
- Record the chain in the catalog so it is queryable:

```bash
$EP append --json '{"kind":"chain","method":"POST","url":"<entry url>","chain_id":"C1","note":"upload XSS + wildcard CORS -> ATO, reports/REPORT-04.md"}'
```

After every confirmed report has received a concrete `## Chain value` result, including `standalone` when no useful combination holds, write the completion record. Do not write it if any report is still unchecked.

```bash
STAGE_C_READY=1
for report in reports/REPORT-*.md; do
  [ -e "$report" ] || continue
  chain_value=$(awk '
    /^## Chain value$/ {in_section=1; next}
    in_section && /^## / {exit}
    in_section && NF {print; exit}
  ' "$report")
  [ -n "$chain_value" ] || { echo "MISSING Chain value: $report"; STAGE_C_READY=0; }
done

if [ "$STAGE_C_READY" -eq 1 ]; then
  STAGE_C_REPORTS=$(find reports -maxdepth 1 -type f -name 'REPORT-*.md' | wc -l)
  STAGE_C_REPORT_SHA256=$(find reports -maxdepth 1 -type f -name 'REPORT-*.md' -print0 \
    | sort -z | xargs -0 -r sha256sum | sha256sum | awk '{print $1}')
  STAGE_C_CHAINS=$(jq -r 'select(.kind=="chain") | .chain_id' "$R/endpoints-events.jsonl" 2>/dev/null | sort -u | wc -l)
  STAGE_C_ESCALATIONS=$(grep -rl 'Escalation of:' hunt/*.md 2>/dev/null | wc -l)
  jq -n \
    --arg phase "$PHASE" \
    --arg completed_at "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --arg report_sha256 "$STAGE_C_REPORT_SHA256" \
    --argjson report_count "$STAGE_C_REPORTS" \
    --argjson chain_count "$STAGE_C_CHAINS" \
    --argjson escalation_count "$STAGE_C_ESCALATIONS" \
    '{phase:$phase,completed_at:$completed_at,all_confirmed_reviewed:true,report_count:$report_count,report_sha256:$report_sha256,chain_count:$chain_count,escalation_count:$escalation_count}' \
    > "$R/stage-c-complete.json"
  cat "$R/stage-c-complete.json"
else
  echo "Stage C incomplete; completion record not written"
fi
```

## UNAUTH lane

This applies when Phase 1 says UNAUTH, or when a non-UNAUTH contract has zero usable auth identities. Stage A runs only its unauthenticated browser subset: DOM XSS, postMessage, open redirect confirmation, and cache deception. For authenticated session, workflow, business-logic, and cross-account classes, retain static, documented, and observed operation candidates as eligible and mark each PARTIAL with missing-auth prerequisite. Use empty eligibility and N/A only when no relevant operation, sink, or state exists. Stage B still runs, with priorities that do not depend on sessions. Do not retry registration, ask for access, or wait.

**Read `## Surface shape` from `hunt/phase-00-recon.md` first.** It changes how hard this mode is worth pushing:

- `crypto-web3` or `mobile-first`: lean in. Every no-account critical in the corpus came from targets of these shapes, and items 1-3 below are where they came from.
- `saas-b2b` or `consumer-b2c`: work the list, but expect thin. Value sits behind the login on these; record what you covered and say plainly in the contract that the unauthenticated surface was limited rather than padding it.
- `infrastructure` or `mixed`: judge from the endpoint catalog, not the label.

Priority order, taken from what the 31 no-account findings actually were:

1. **Secrets in publicly downloadable artifacts.** JS bundles and source maps in `raw/js/`, pulled by Phase 0 and augmented by Phase 1's authenticated walk. Production API keys, signing secrets, SDK keys, cloud credentials. This produced a hardcoded Zendesk JWT signing secret, a Helius key in a Next.js bundle, an RSA key in a native lib, AES keys in an APK and an iOS app, a DreamFactory key.
2. **Exposed unauthenticated services.** GraphQL introspection, Prometheus `/metrics`, Spring actuator, Hasura, Supabase with weak RLS, admin panels, Swagger. Produced unauth Hasura user data, Prometheus leaking Bitcoin data, misconfigured Supabase RLS.
3. **Unauth API discovery and BOLA** on public endpoints. Every shape in the catalog with no auth state, probed for object access by ID.
4. **Auth bypass on pre-auth endpoints.** Login, activate, reset, verify. Endpoints that return real data before a session exists.
5. **CI and supply chain excluding package-namespace takeover.** Unpinned installers, mutable tags, workflow injection.

One exception to the web-only rule: if the program's scope includes a mobile app and the target is crypto/web3 or mobile-first, an APK or IPA is a publicly downloadable artifact and item 1 applies to it. Extract and scan for hardcoded secrets only. Anything beyond static secret extraction belongs to the mobile pipeline.

## Recording findings

### hunt/ angle files

`hunt/` is your only memory across compaction. An angle not in a file gets retested.

Write the file the moment you pick an angle, **before** testing. Never start a second angle while the first has no file. `ls hunt/` first; `phase-00` and `phase-01` exist, continue at the next free NN as `phase-NN-<slug>.md` where the slug names the angle YOU tested. `CLOSEOUT.md` and `RECON-NOTES.md` are reserved for the close-out phase; never use those names and never write into them.

One angle per file: Angle / Hypothesis / Tried (referencing `raw/`) / Result / Status. Status is the last line and is one of `DEAD`, `PARTIAL`, `SKIPPED`, `CONFIRMED-<SEVERITY>`. `SKIPPED` requires exact mode or prerequisite reason. Extend a `PARTIAL` or `CONFIRMED` in place rather than opening a new file for the same root cause.

A subagent's confirmed lead is your angle to file. Record it like any other.

**Recording DEAD ends matters more than recording wins.** A dead angle you did not write down costs a goal cycle the same hours you just spent.

### reports/

You are the only writer.

Write a report for **every confirmed MEDIUM-or-above**, not just criticals. Highs and mediums are real money. Drop low and info: note in `hunt/` only if it chains.

On confirm, write `reports/REPORT-NN.md` (next free NN) NOW, before the next angle. A bug left only in `hunt/` or a subagent verdict dies on compaction.

`ls reports/` first. New class, root cause, or endpoint means a new file. Same root cause pushed further means edit the existing one: bump severity, add `## Escalation` and `Escalation of: reports/<file>.md` to the angle file.

#### Format

**`$YOUR_HELPERS_ROOT/report-format.md` is the canonical spec.** Read it before writing your first report. Headings are verbatim and downstream triage parses them; the corpus currently carries the same section under five different names because nobody specified it.

Headings, in order: `## Severity`, `## Summary`, `## Description`, `## Impact`, `## Affected`, `## Evidence`, `## Reproduction`, `## Component findings`, `## Chain value`, `## Provenance`.

Three rules decide whether a report survives, so they are repeated here:

- **Severity is one bare uppercase word on its own line.** `CRITICAL | HIGH | MEDIUM | LOW | INFO`. Triage greps it; `Medium (possibly High)` is unparseable.
- **Provenance is mandatory, detected rather than guessed, and written by the shell.** After writing a report, run `stamp_report reports/REPORT-NN.md "<found by>"`. For orchestrator work, found-by is `orchestrator, stage A` or `stage C chain`. For delegated work, include returned identity verbatim, for example `subagent, stage B, lead L07, determined by claude:model-slug, effort high`. `Model` stamped by helper is report-writer model. Keep delegated determining identity in `Found by`; runner records structured run and cycle attribution separately. Helper appends phase, writer provider/model/effort and UTC date, and refuses double-stamp. Attribution reconstructed later is ambiguous; record it at write time.
- **Impact must answer "what does an attacker ACTUALLY do with this?"** Demonstrated outcome, not a missing control. The triage gate applies exactly that test and drops anything that fails it, however true the finding is. If the honest answer needs a precondition you did not prove, leave the angle `PARTIAL` instead of filing.

The same ref carries the `SENSITIVE-FINDINGS.md` entry format. It also shows the platform submission shape, which is different and is **not** written here: that happens after triage, in the escalate phases, built from this report.

Then close the loop in the catalog:

```bash
$EP append --json '{"kind":"test","method":"POST","url":"<url>","test":"idor","result":"confirmed","severity":"high","report":"reports/REPORT-03.md","evidence":"raw/responses/idor-summary.json","evidence_shape":"POST https://target/path","baseline_evidence":"raw/responses/idor-owner-control.txt","attack_evidence":"raw/responses/idor-cross-account.txt","verification_evidence":"raw/responses/idor-owner-verify.txt"}'
```

## Stop condition

Not a bug count. You are done when:

1. `python3 "$COVERAGE_MATRIX" . validate` exits zero and `hunt/phase-02-coverage.md` shows all 47 rows terminal.
2. Every `$R/eligibility/<class>-remaining.txt` is empty. Raw `$EP pending` output may still contain shapes excluded as inapplicable. Partial and policy-excluded shapes remain visible as PARTIAL coverage, never full completion.
3. Every confirmed medium-or-above has a `reports/` file.
4. Every angle attempted has a `hunt/` file with a terminal Status.
5. `raw/leads.jsonl` has no lead left in `queued` or `dispatched`.
6. Stage C has run: every confirmed finding has been checked for chains and for the scale question, with the result recorded either as an escalation or as a `DEAD` chain note.
7. `raw/phase02-identity-lane.json` records zero, one, or two identities, and `raw/phase02-disruptive-tail.json` records valid overall status plus itemized checks. `completed` is rejected if any applicable item did not complete.
8. `python3 "$MOBILE_HANDOFF_HELPER" validate` exits zero. No imported mobile
   candidate remains queued or dispatched, and every terminal result has evidence.

**Budget guidance.** Aim for roughly 90-120 minutes of contiguous work. On a wildcard scope with hundreds of shapes you will not clear the catalog; work in the class-matrix order, and record what you did not reach rather than leaving it silently pending. A truthful partial map beats a padded complete-looking one.

## Depth versus breadth

When something looks bigger than a single verdict mid-sweep, file the report at the severity you can prove, note the escalation path in the angle file, and keep going. Come back to it in Stage C with the rest of the map in hand, which is when you can actually see what it chains with.

Do not spend the sweep's budget on one deep chain while half the catalog is unverified. Equally, do not skip Stage C: an unchained set of mediums undersells what you already found, and no later phase will chain them for you.

---

## What NOT to do
- Do NOT chase depth BEFORE coverage is recorded. Chaining after the sweep is Stage C and is required; abandoning the catalog mid-way to follow one lead is what this ordering prevents.
- Do NOT leave a tested shape without a `test` event. An unrecorded dead end is a re-test later.
- Do NOT run a systematic injection sweep. Opportunistic only, on params already surfaced, after everything above it.
- Do NOT chase CORS or enumeration oracles as standalone findings.
- Do NOT let a subagent touch your Chrome, write `reports/`, or talk to the user.
- Do NOT spawn more than 3-4 concurrent subagents. Use fewer when the surface does not justify another bundle.
- Do NOT let two actors use the same identity, object, browser, or mutable workflow concurrently.
- Do NOT skip bidirectional A-to-B and B-to-A replay when two authenticated identities exist.
- Do NOT run disruptive auth, race, idempotency, or scale checks before cross-account and normal coverage are terminal.
- Do NOT move a lockout or rate test from B to A after a stop signal, rotate around the counter, or wait for cooldown.
- Do NOT skip Stage A wholesale in UNAUTH mode. The auth-gated classes go, the browser-driven ones stay.
- Do NOT treat UNAUTH as a thin run.
- Do NOT default ACCESS_MODE to UNAUTH because the parse failed. Read the contract.
- Do NOT release the Phase 1 browser profiles. Close-out releases them.
- Do NOT use direct `systemctl` or bare `browser-profile-command acquire` to restore an inactive Phase 1 profile.
- Do NOT test hosts outside canonical `raw/scope-hosts.txt`. Evidence-backed first-party functional siblings in that file are target surface and should be tested. Third-party providers and explicitly excluded hosts are not.
- Do NOT add headers the program forbids, and do NOT omit a header or rate limit the program mandates.
- Do NOT connect to VNC.

---

## Phase complete: stamp finish time

```bash
python3 "$MOBILE_HANDOFF_HELPER" validate || {
  echo "ERROR: imported mobile handoff has non-terminal or unsupported results"
  exit 1
}
```

```bash
python3 - "$R/phase02-browser-coverage.jsonl" <<'PY'
import json, sys
from pathlib import Path
path = Path(sys.argv[1])
rows = []
for number, line in enumerate(path.read_text(errors="replace").splitlines(), 1):
    if not line.strip(): continue
    try: row = json.loads(line)
    except json.JSONDecodeError: raise SystemExit(f"invalid browser coverage JSON line {number}")
    if row.get("status") not in {"mapped", "tested", "partial", "blocked"}:
        raise SystemExit(f"nonterminal browser coverage line {number}")
    if not row.get("surface") or not isinstance(row.get("actions"), list):
        raise SystemExit(f"incomplete browser coverage line {number}")
    rows.append(row)
if not rows: raise SystemExit("missing bounded browser coverage")
print(f"browser coverage rows={len(rows)} terminal=yes")
PY

$EP rebuild
$EP stats

# Hard gate. Helper re-renders hunt/phase-02-coverage.md and exits nonzero for
# missing eligibility, malformed test events, remaining shapes, missing target
# records, or target angle files without terminal Status.
python3 "$COVERAGE_MATRIX" . validate || {
  echo "PHASE 02 INCOMPLETE: inspect hunt/phase-02-coverage.md"
  exit 1
}

python3 "$ORPHAN_AUDIT" . validate || {
  echo "PHASE 02 INCOMPLETE: invalid exclusions or unrouted high-value operation candidates"
  exit 1
}

[ -s "$R/stage-c-complete.json" ] || {
  echo "PHASE 02 INCOMPLETE: missing Stage C completion record"
  exit 1
}

jq -e '.identity_lane == "dual" or .identity_lane == "single" or .identity_lane == "unauth"' \
  "$R/phase02-identity-lane.json" >/dev/null 2>&1 || {
  echo "PHASE 02 INCOMPLETE: missing or invalid identity lane record"
  exit 1
}

jq -e '
  (.status == "completed" or .status == "partial" or .status == "not-applicable" or .status == "policy-excluded")
  and (.reason | length > 0)
  and (.checks | type == "array" and length > 0)
  and all(.checks[];
    ((.name | type) == "string" and (.name | length) > 0)
    and (.status == "completed" or .status == "partial" or .status == "not-applicable" or .status == "policy-excluded")
    and ((.reason // "") | length > 0))
  and (if .status == "completed" then all(.checks[]; (.applicable != true) or .status == "completed") else true end)
  and (if .identity_lane == "dual" then
    any(.checks[]; .name == "password-email-change")
    and any(.checks[]; .name == "reset-completion")
    and (((.reason // "") | test("preserv.*(closeout|close-out)"; "i")) | not)
    and all(.checks[]; (((.reason // "") | test("preserv.*(closeout|close-out)"; "i")) | not))
  else true end)
' \
  "$R/phase02-disruptive-tail.json" >/dev/null 2>&1 || {
  echo "PHASE 02 INCOMPLETE: missing or invalid disruptive tail record"
  exit 1
}

if jq -e 'select(.status=="queued" or .status=="dispatched")' "$R/leads.jsonl" >/dev/null 2>&1; then
  echo "PHASE 02 INCOMPLETE: queued or dispatched leads remain"
  exit 1
fi

# Final callback poll is complete. Stop only the <YOUR_OOB_TOOL> process whose command
# matches this target's output path, then preserve proof for Phase 03.
OAST_PID_FILE="$R/phase02-oast.pid"
OAST_CLEANUP="$R/phase02-oast-cleanup.txt"
: > "$OAST_CLEANUP"
if [ -s "$OAST_PID_FILE" ]; then
  OAST_PID=$(head -n 1 "$OAST_PID_FILE")
  case "$OAST_PID" in
    ''|*[!0-9]*)
      echo "FAILED: invalid <YOUR_OOB_TOOL> PID file" | tee -a "$OAST_CLEANUP"
      echo "PHASE 02 INCOMPLETE: OAST cleanup ownership cannot be verified"
      exit 1
      ;;
  esac
  if [ -n "$OAST_PID" ] && kill -0 "$OAST_PID" 2>/dev/null; then
    OAST_CMD=$(tr '\0' ' ' < "/proc/$OAST_PID/cmdline" 2>/dev/null)
    case "$OAST_CMD" in
      *<YOUR_OOB_TOOL>-client*"$YOUR_TEMP_ROOT/oast-interactions.json"*)
        kill -TERM "$OAST_PID"
        for _ in 1 2 3 4 5; do
          kill -0 "$OAST_PID" 2>/dev/null || break
          sleep 1
        done
        ;;
      *)
        echo "FAILED: PID $OAST_PID does not match this target: $OAST_CMD" | tee -a "$OAST_CLEANUP"
        echo "PHASE 02 INCOMPLETE: refusing to stop unowned process"
        exit 1
        ;;
    esac
  fi
  if [ -n "$OAST_PID" ] && kill -0 "$OAST_PID" 2>/dev/null; then
    echo "FAILED: target <YOUR_OOB_TOOL> PID $OAST_PID remains active" | tee -a "$OAST_CLEANUP"
    echo "PHASE 02 INCOMPLETE: OAST cleanup failed"
    exit 1
  fi
  echo "VERIFIED: target <YOUR_OOB_TOOL> PID ${OAST_PID:-unknown} is stopped" | tee -a "$OAST_CLEANUP"
else
  echo "VERIFIED: no <YOUR_OOB_TOOL> PID was recorded" | tee -a "$OAST_CLEANUP"
fi

if [ -s "$R/phase02-owned-listeners.md" ] \
   && grep -qE '^ACTIVE[[:space:]]*\|' "$R/phase02-owned-listeners.md"; then
  echo "PHASE 02 INCOMPLETE: owned listener cleanup remains ACTIVE"
  exit 1
fi

ls reports/ 2>/dev/null | wc -l | xargs echo "reports written:"
find hunt -maxdepth 1 -type f -name 'phase-02-*.md' ! -name 'phase-02-coverage.md' \
  | wc -l | xargs echo "Phase 02 angle files:"

$YOUR_HUNT_BIN/hunt-phase-event finish \
  '{{platform}}' '{{handle}}' '{{target_norm}}' phase-02-sweep true
```
