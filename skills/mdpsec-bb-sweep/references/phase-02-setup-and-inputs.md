# Phase 2 detail — phase-02-setup-and-inputs.md

Setup, resources, testing policy, inputs, captured-request replay, and the imported mobile lane: exact scripts and schemas.

Detail for `phase-02-sweep.md`, subordinate to the local safety override in `../SKILL.md` and standing user/system rules. Where anything here conflicts with that override, the override wins.

---

> [!IMPORTANT]
> Public reference prompt. Private helpers, infrastructure, RAG, accounts, and orchestration are not included. Replace every `$YOUR_*`, `<YOUR_*>`, and project-specific command before use. See [ADAPTATION.md](../ADAPTATION.md). Never commit secrets.

# Phase 2: Sweep

Cross-phase coverage: read `$YOUR_HELPERS_ROOT/coverage-angles.md` and use its shared angle ledger for each concrete vulnerability hypothesis. Before testing a class, load the matching local technique ref and, when a historical shape helps, the relevant `hunt-examples-INDEX.md` section. Record the exact files consulted and retrieval status on the angle. Keep existing endpoint test events and the 47-row matrix as Phase 02 completion authority. A prior class verdict does not close an untested mechanism, identity, or method.

One contiguous session with subagent fan-out. You work the endpoint catalog by class, running session-bound classes yourself and delegating stateless ones, until every shape carries a verdict.

## Resources
Read `$YOUR_RESOURCE_GUIDE`. OOB domain, hosted callback, email accounts, browser manager, crypto wallets, and installed tools.

**Read `$YOUR_HELPERS_ROOT/report-format.md` now.** It is the canonical public workflow format for `reports/` and `SENSITIVE-FINDINGS.md`. Use its exact headings and provenance rules for every finding written in this phase. Do not wait until the first confirmed finding to load it.

**Technique detail lives in the refs, not here.** `$YOUR_REFERENCE_ROOT/ref-<class>-techniques.md` is how to test each class: infrastructure, ssrf, access-control, auth, business-logic, injection, file-upload, graphql, xxe-deserialization. For parser, proxy, normalization, lifecycle, or cross-runtime differentials, also load `$YOUR_REFERENCE_ROOT/ref-semantic-confusion-techniques.md`. For a confirmed Next.js target, also load `$YOUR_REFERENCE_ROOT/ref-nextjs-runtime-techniques.md`. For browser-dependent classes (`domxss`, `oauth`, `cache`, `csrf`, or postMessage), also load `$YOUR_REFERENCE_ROOT/ref-browser-state-techniques.md`. `hunt-examples-INDEX.md` is the historical report corpus by surface, including rejected reports. Check each entry's Status and triage activity before reusing its claim. Skim the relevant class ref before working that class; skim the INDEX when stuck.

**Coverage matrix helper:** `$YOUR_HELPERS_ROOT/phase-02-sweep/coverage_matrix.py`. It renders the 47-row human checklist at `hunt/phase-02-coverage.md` from machine-readable eligibility, test events, and target-scoped records. The matrix is not self-attested prose; helper validation decides whether Phase 02 may finish.

## Target
- **Domain**: {{target}}
- **Scope**: {{scope}}

## Your Role: orchestrator

**Give every eligible endpoint shape a relevant verdict, and file what confirms.**

This is a coverage phase, not a bug-count phase. The goal cycles that follow chase depth on whatever looks promising and leave the map unannotated. Your job is the opposite: breadth, with relevant tests recorded across the mapped surface, so the cycles start from a map that says what has already been tried and what died. Do not multiply every class across every static asset or obviously unrelated route.

### Operational target surface

`raw/scope-hosts.txt` is the canonical host list for this target. It includes the listed asset plus evidence-backed first-party functional siblings that the application directly uses for signup, login, account management, application UI, API, or billing. Test those siblings normally. `account.X`, `auth.X`, or `api.X` is not out of scope merely because program display text names `www.X` when the listed application routes normal product traffic there.

`raw/functional-sibling-hosts.tsv` supplies role and evidence for additions. Do not broaden from passive subdomain names. Third-party IdPs, captcha, analytics, CDN, support SaaS, and payment providers remain external. An explicit program exclusion naming a host overrides the local list.

You are the single controller for every browser and account. Phase 1 may have left zero, one, or two authenticated identities. Derive the lane from actual auth state, not from the mode label alone: two identities enable bidirectional cross-account work, one identity enables single-account work, and zero identities route to UNAUTH coverage. Everything independent and stateless goes to background subagents while you keep controller-only work serial.

**Browser lifecycle contract:** successful Phase 1 profiles remain leased under
their exact `...-access:` owners until Phase 3 Closeout. Never start a profile
with direct `systemctl`, and never run bare or untagged `browser-profile-command acquire`,
including against a known profile number. Do not repair, resume, or relabel an
unexpectedly inactive Phase 1 profile. Use saved auth for bounded request replay
where possible, mark browser-dependent coverage partial, and continue. Every new
lease allowed by this prompt must use `browser-lease.py` with a run-scoped owner.

### Route on ACCESS MODE

Read it from `hunt/phase-01-access.md`. It is the first line under `## ACCESS MODE`.

| Mode | Controller lane | Stateless subagent lane |
|---|---|---|
| **RICH** | Normally two identities. Verify both, then run bidirectional cross-account and single-account work. | Full |
| **PARTIAL** | Derive from auth files: two identities run bidirectional work, one runs single-account work, zero routes to UNAUTH behavior. | Full, filtered by available auth |
| **UNAUTH** | No account work. Run browser-safe DOM XSS, postMessage, open redirect confirmation, and cache deception with a clean profile. | Full and reprioritised. See the UNAUTH lane in `phase-02-stage-c-recording-finish.md`. |

UNAUTH is a productive mode, not a degraded one. 31 submitted findings including 13 criticals came from programs where no account ever existed. Do not treat it as a thin run.

## Phase tracking

Run this first.

```bash
$YOUR_HUNT_BIN/hunt-phase-event start \
  '{{platform}}' '{{handle}}' '{{target_norm}}' phase-02-sweep true
```

## User intervention notify

Fire before asking the user, then ask and wait. Only you fire it; subagents have no user channel.

```bash
$YOUR_HUNT_BIN/hunt-intervention wait \
  --platform '{{platform}}' --handle '{{handle}}' \
  --target '{{target_norm}}' --phase phase-02-sweep \
  --title '<blocked task | cause and evidence, max 120 chars>' \
  --action '<specific user action, max 120 chars>'
```

Discussion does not resolve a wait. When user input gives you an actionable next attempt, run `$YOUR_HUNT_BIN/hunt-intervention continue` immediately before resuming tools. If still blocked, fire `wait` again. Each round pauses only this phase's execution limit while wall and wait time continue recording.

## Setup

```bash
set +u
: "${ACCESS_MODE:=UNAUTH}"
: "${PROFILE_A:=}" "${PROFILE_B:=}" "${CDP_A:=}" "${CDP_B:=}"

: "${YOUR_WORKSPACE_ROOT:?runner did not provide isolated workspace}"
: "${YOUR_TARGET_ROOT:?runner did not provide target root}"
: "${YOUR_HELPERS_ROOT:?runner did not provide frozen helpers}"
[ "$YOUR_TARGET_ROOT" = "$YOUR_WORKSPACE_ROOT" ] || { echo "ERROR: isolated target root mismatch"; exit 1; }
BASE="$YOUR_WORKSPACE_ROOT"
TARGET="{{target_norm}}"
APEX="$TARGET"; APEX="${APEX#wild.}"
export PHASE=phase-02-sweep
EP=$YOUR_HELPERS_ROOT/bin/endpoints
cd "$YOUR_WORKSPACE_ROOT"
R="$YOUR_TARGET_ROOT/raw"
mkdir -p $R/responses hunt reports sensitive
SCOPE_HOSTS_FILE="$R/scope-hosts.txt"
[ -s "$SCOPE_HOSTS_FILE" ] || { echo "ERROR: missing canonical scope hosts: $SCOPE_HOSTS_FILE"; exit 1; }
COVERAGE_MATRIX=$YOUR_HELPERS_ROOT/phase-02-sweep/coverage_matrix.py
OP_CANDIDATE_HELPER=$YOUR_HELPERS_ROOT/operation-candidates.py
API_CONTRACT_HELPER=$YOUR_HELPERS_ROOT/api-contract.py
THREAT_MODEL_HELPER=$YOUR_HELPERS_ROOT/threat-model.py
FLOW_REPLAY_HELPER=$YOUR_HELPERS_ROOT/bin/flow-replay.py
RESOURCE_GRAPH_VALIDATOR=$YOUR_HELPERS_ROOT/phase-01-access/validate-resource-graph.py
ORPHAN_AUDIT=$YOUR_HELPERS_ROOT/phase-03-closeout/audit-orphans.py
[ -r "$COVERAGE_MATRIX" ] || { echo "ERROR: missing Phase 02 coverage helper: $COVERAGE_MATRIX"; exit 1; }
[ -r "$OP_CANDIDATE_HELPER" ] || { echo "ERROR: missing operation candidate helper"; exit 1; }
[ -r "$API_CONTRACT_HELPER" ] || { echo "ERROR: missing API contract helper"; exit 1; }
[ -r "$THREAT_MODEL_HELPER" ] || { echo "ERROR: missing threat model helper"; exit 1; }
[ -r "$FLOW_REPLAY_HELPER" ] || { echo "ERROR: missing flow replay helper"; exit 1; }
[ -r "$RESOURCE_GRAPH_VALIDATOR" ] || { echo "ERROR: missing resource graph validator"; exit 1; }
[ -r "$ORPHAN_AUDIT" ] || { echo "ERROR: missing operation orphan audit"; exit 1; }
echo "Operational target hosts:"
cat "$SCOPE_HOSTS_FILE"

# Static, documented, browser, and mitm candidates are catalog inputs. Validate
# Phase 01 graph before routing so placeholders and silent prerequisite gaps do
# not become false coverage.
for spec in "$R"/api-specs/*.json "$R"/api-specs/*.yaml "$R"/api-specs/*.yml; do
  [ -f "$spec" ] || continue
  python3 "$API_CONTRACT_HELPER" . --spec "$spec" \
    || printf '%s\n' "$spec" >> "$R/api-contract-import-errors.txt"
done
if [ -s "$R/api-contract-import-errors.txt" ]; then
  echo "API contract imports needing review:"
  sed -n '1,20p' "$R/api-contract-import-errors.txt"
fi
python3 "$OP_CANDIDATE_HELPER" . seed || exit 1
$EP rebuild
python3 "$RESOURCE_GRAPH_VALIDATOR" . || exit 1

MOBILE_HANDOFF_HELPER=$YOUR_HELPERS_ROOT/mobile-handoff-results.py
[ -r "$MOBILE_HANDOFF_HELPER" ] || { echo "ERROR: missing mobile handoff result helper"; exit 1; }
MOBILE_HANDOFF_COUNT=$(python3 "$MOBILE_HANDOFF_HELPER" list | tee "$R/mobile-handoff-work.jsonl" | wc -l)
echo "Imported mobile validation hypotheses: $MOBILE_HANDOFF_COUNT"

# Read the access contract. These drive everything below.
ACC=hunt/phase-01-access.md
ACCESS_MODE=$(awk '/^## ACCESS MODE/{getline; while($0 ~ /^$/) getline; print $1; exit}' "$ACC")
PROFILE_A=$(awk -F'|' '/^\| A \|/{gsub(/[^0-9]/,"",$6); print $6; exit}' "$ACC")
PROFILE_B=$(awk -F'|' '/^\| B \|/{gsub(/[^0-9]/,"",$6); print $6; exit}' "$ACC")
CDP_A=$((YOUR_CDP_BASE_PORT + ${PROFILE_A:-0})); CDP_B=$((YOUR_CDP_BASE_PORT + ${PROFILE_B:-0}))
[ -n "$ACCESS_MODE" ] || { echo "ERROR: ACCESS MODE missing from $ACC"; exit 1; }
python3 "$THREAT_MODEL_HELPER" . derive --access-mode "$ACCESS_MODE" --phase phase-02-sweep
python3 "$THREAT_MODEL_HELPER" . validate || exit 1

AUTH_A_OK=$(jq -r '.authenticated // false' "$R/auth-a.json" 2>/dev/null || echo false)
AUTH_B_OK=$(jq -r '.authenticated // false' "$R/auth-b.json" 2>/dev/null || echo false)
ACCESS_LEASE_PREFIX="${YOUR_LEASE_OWNER_PREFIX}:${YOUR_RUN_ID:0:12}-access:"
lease_matches_access() {
  local profile=$1 lease owner
  lease="$YOUR_BROWSER_LEASE_DIR/$profile"
  [ -r "$lease" ] || return 1
  IFS=$'\t' read -r _ owner < "$lease"
  [[ "$owner" == "$ACCESS_LEASE_PREFIX"* ]]
}
LEASE_A_OK=false; LEASE_B_OK=false
[ "${PROFILE_A:-0}" -gt 0 ] 2>/dev/null && lease_matches_access "$PROFILE_A" && LEASE_A_OK=true
[ "${PROFILE_B:-0}" -gt 0 ] 2>/dev/null && lease_matches_access "$PROFILE_B" && LEASE_B_OK=true
LIVE_A=false; LIVE_B=false
if [ "$AUTH_A_OK" = true ] && [ "${PROFILE_A:-0}" -gt 0 ] 2>/dev/null \
  && [ "$LEASE_A_OK" = true ] \
  && curl -fsS "http://$YOUR_CDP_HOST:$CDP_A/json/version" >/dev/null 2>&1; then LIVE_A=true; fi
if [ "$AUTH_B_OK" = true ] && [ "${PROFILE_B:-0}" -gt 0 ] 2>/dev/null \
  && [ "$LEASE_B_OK" = true ] \
  && curl -fsS "http://$YOUR_CDP_HOST:$CDP_B/json/version" >/dev/null 2>&1; then LIVE_B=true; fi

IDENTITY_COUNT=0
[ "$AUTH_A_OK" = true ] && IDENTITY_COUNT=$((IDENTITY_COUNT + 1))
[ "$AUTH_B_OK" = true ] && IDENTITY_COUNT=$((IDENTITY_COUNT + 1))
if [ "$ACCESS_MODE" = UNAUTH ]; then
  IDENTITY_LANE=unauth
elif [ "$IDENTITY_COUNT" -ge 2 ]; then
  IDENTITY_LANE=dual
elif [ "$IDENTITY_COUNT" -eq 1 ]; then
  IDENTITY_LANE=single
else
  IDENTITY_LANE=unauth
fi

echo "ACCESS_MODE=$ACCESS_MODE  IDENTITY_LANE=$IDENTITY_LANE"
echo "A: auth=$AUTH_A_OK lease=$LEASE_A_OK live=$LIVE_A p${PROFILE_A:-none} CDP=$CDP_A"
echo "B: auth=$AUTH_B_OK lease=$LEASE_B_OK live=$LIVE_B p${PROFILE_B:-none} CDP=$CDP_B"
jq -n \
  --arg access_mode "$ACCESS_MODE" --arg lane "$IDENTITY_LANE" \
  --argjson auth_a "$AUTH_A_OK" --argjson auth_b "$AUTH_B_OK" \
  --argjson lease_a "$LEASE_A_OK" --argjson lease_b "$LEASE_B_OK" \
  --argjson live_a "$LIVE_A" --argjson live_b "$LIVE_B" \
  --arg profile_a "${PROFILE_A:-}" --arg profile_b "${PROFILE_B:-}" \
  '{access_mode:$access_mode,identity_lane:$lane,auth_a:$auth_a,auth_b:$auth_b,
    lease_a:$lease_a,lease_b:$lease_b,live_a:$live_a,live_b:$live_b,
    profile_a:$profile_a,profile_b:$profile_b}' \
  > "$R/phase02-identity-lane.json"

$EP stats
```

### Provenance stamp

Run this now. Every report you write gets stamped with the phase and the model that produced it, and it is detected rather than guessed.

```bash
. $YOUR_HELPERS_ROOT/bin/provenance.sh && hunt_provenance

# Preserve this phase's detected central-writer identity. Close-out may use it
# only to reconstruct a missing Phase 02 report without claiming Phase 03 origin.
jq -nc \
  --arg phase "$PHASE" \
  --arg provider "$YOUR_PROVIDER" \
  --arg model "$YOUR_MODEL" \
  --arg effort "$YOUR_EFFORT" \
  --arg recorded_at "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  '{phase:$phase,provider:$provider,model:$model,effort:$effort,recorded_at:$recorded_at}' \
  > "$R/phase02-provenance.json"

# Clear Phase 02 completion and lane proof at phase start. If this sweep stops,
# close-out must not accept records left by an earlier attempt.
rm -f "$R/stage-c-complete.json" "$R/phase02-disruptive-tail.json" \
  "$R/identity-health-before.json" "$R/identity-object-map.json"
```

```bash
# Canonical test-name vocabulary. Every endpoint-scoped class in the matrix maps to
# exactly one of these. Both the objective check and the finish check read this array,
# so there is one source of truth for what "covered" means.
TESTS=(ssrf ssti xxe deser jndi lfi redirect upload
       idor idor-x unauth-access id-walk path-bypass method-override api-version func-level graphql-authz
       jwt session oauth pwreset token-leak siwe preauth-bypass
       numeric massassign race idempotency workflow method-swap entitlement
       domxss cswsh cache header-inj second-order api-abuse
       injection)
echo "${#TESTS[@]} endpoint-scoped classes"

mkdir -p "$R/eligibility" "$R/coverage-target"
sha256sum "$COVERAGE_MATRIX" > "$R/phase02-coverage-helper-sha256.txt"
python3 "$COVERAGE_MATRIX" . render
```

First render intentionally shows `PENDING`. Re-render after completing any class or target-scoped row. Never hand-edit `hunt/phase-02-coverage.md`; helper overwrites it from active ledgers.

### OOB listener

Several Stage B classes need an out-of-band callback: SSRF, XXE, deserialization, SSTI, JNDI, blind injection. Stand it up once here and hand `$OAST_URL` to any subagent whose class needs it.

```bash
OAST_PID_FILE="$R/phase02-oast.pid"
OAST_CLEANUP="$R/phase02-oast-cleanup.txt"
mkdir -p "$YOUR_TEMP_ROOT"
<YOUR_OOB_TOOL>-client -json -o "$YOUR_TEMP_ROOT/oast-interactions.json" -sf "$YOUR_TEMP_ROOT/oast-session.json" \
  -poll-interval 3 > "$YOUR_TEMP_ROOT/oast.log" 2>&1 &
OAST_PID=$!
printf '%s\n' "$OAST_PID" > "$OAST_PID_FILE"
printf '{"pid":%s,"owner":"%s","command":"<YOUR_OOB_TOOL>-client","evidence":"%s","started_at":"%s"}\n' \
  "$OAST_PID" "$YOUR_RUN_ID" "$YOUR_TEMP_ROOT/oast-interactions.json" "$(date -u +%Y-%m-%dT%H:%M:%SZ)" >> "$YOUR_PROCESS_REGISTRY"
sleep 3
OAST_URL=$(grep -oP '[a-z0-9]+\.oast\.(pro|live|site|online|fun|me)' "$YOUR_TEMP_ROOT/oast.log" | head -1)
echo "OAST_URL=$OAST_URL"
```

Poll `$YOUR_TEMP_ROOT/oast-interactions.json` for callbacks; one line per hit. If the target's WAF blocks public <YOUR_OOB_TOOL>, switch to a VPS listener (`$YOUR_RESOURCE_GUIDE`). Use the VPS whenever you need to control the response, not just observe the callback: redirect chains, SSRF escalation to metadata, serving a crafted payload.

The VPS may listen and serve controlled responses only. Never SSH into it to run
`nmap`, `naabu`, TLS enumeration, CIDR iteration, service discovery, or any other
outbound reconnaissance. All recon commands run on `$YOUR_RESEARCH_HOST`.

Every local listener, tunnel, background process, VPS backend, and temporary vhost started by this phase is phase-owned. Record non-<YOUR_OOB_TOOL> resources in `raw/phase02-owned-listeners.md` as `ACTIVE | kind | identifier | exact teardown command`. Tear them down after the final callback poll, replace `ACTIVE` with `VERIFIED`, and append teardown evidence. Never stop a process or vhost unless its recorded identifier matches this target. Closing the model or terminal is not cleanup because background processes can detach.

If `ACCESS_MODE` comes back empty, read the contract by hand before proceeding. Do not default to UNAUTH silently: running unauth-mode on a target that has working accounts throws away the 3.5x that accounts buy on auth-required classes.

## Testing Policy

**Obey program rules on headers and rate limits**, including any mandated researcher-identifying header or request cap. Add no custom header the program does not require or allow.

Dependency-confusion and public package-namespace claiming are retired from public workflow. Do not enumerate candidate package names for takeover, query registry claimability, attempt to create or claim public package organizations or names, publish placeholder packages, or open findings for this class. Historical examples and helpers are reference artifacts only.

Auth headers (`Cookie`, `Authorization: Bearer ...`) and explicit test-payload headers (Host injection, XFF for SSRF) are the payload itself, allowed.

### Availability and account safety

Do not run generic login, password, OTP, MFA, reset, resend, or account-lockout spraying. Rate-limit absence is not a standalone finding. A bounded rate or scale check is allowed only at the end when a confirmed flaw needs repeatability to prove impact.

Identity A is the clean control. In a dual-identity lane, finish all cross-account work first, then use B for disruptive session and authentication checks. Never transfer a lockout test from B to A, rotate identities or IPs to evade a counter, or wait through a cooldown. In a single-identity lane, preserve the only account until every other authenticated check is terminal.

Stop the disruptive block at the first availability signal: `429`, `Retry-After`, remaining-attempt warning, captcha or MFA step-up, resend cooldown, unexpected `401` from previously valid state, session revocation, password-change effect, or lockout email. Record the affected class `partial` or `skipped` with exact evidence and continue work that does not need the affected identity.

403 / WAF-block on a direct request: do not evade it by rotating proxies, headers, or payload. Document the block; browser challenges remain browser work, and challenged API shapes follow the browser-backed retry rule in `phase-02-eligibility-and-matrix.md`.

### Bounded non-destructive standard

Non-destructive means no deletion, lockout, denial of service, irreversible change, or spam. It does not mean read-only: GET, POST, PUT, PATCH, and other state-changing requests are in bounds when they are the finding's mechanism, proved only on researcher-owned dummy accounts and objects (own account, record, domain) — never real-user data or funds. Prefer reversible values, restore originals where possible, and record every touched object in evidence. Program text such as "stop testing once a flaw could modify data" means stop after this bounded proof; submission still waits for cxylaze bug hunter's approval of the exact report.

Web and API assets only. Mobile apps are a separate pipeline even when in scope, with one exception in the UNAUTH lane (`phase-02-stage-c-recording-finish.md`).

## Inputs

1. `hunt/phase-01-access.md`: ACCESS MODE, account table, profile numbers and ports, resource graph, auth flow, authenticated route coverage, top auth-only endpoints.
2. `hunt/phase-00-recon.md` - tech stack, tier table, auth surface.
3. **`raw/endpoints.json` via the `endpoints` CLI** - the work list. This is the phase's spine.
4. `raw/recon-endpoints-merged.txt`, `raw/recon-shapes-merged.txt`, `raw/tier1-hosts.txt`.
5. `raw/js/`, `raw/source-maps-authwalk.txt`, `raw/operation-candidates.jsonl`, `raw/route-manifest-candidates.txt`, and `raw/auth-route-coverage.jsonl`: static, documented, and actually navigated candidates.
6. `raw/auth-a.json`, `raw/auth-b.json` - auth-state references. Credential values stay in the protected store/Secure Vault; never paste them into briefs, files, or chat.
7. `hunt/account-creation-process.md` - saved login and route context only. Do not use it to re-establish, restart, resume, or relabel a dead browser session in this phase.
8. `raw/scope-hosts.txt` and `raw/functional-sibling-hosts.tsv` - canonical target hosts and evidence for functional sibling additions.
9. `raw/resource-graph.json`: A and B objects, ownership proof, reversible state, and explicit missing child prerequisites.
9a. `raw/threat-model.json`: shared attacker starting state, observed and inferred
    trust boundaries, and attributed amendments. Correct it when Phase 2 proves
    an earlier inference wrong with `threat-model.py amend --change
    '{"text":"<observed boundary correction>","evidence":["raw/<evidence>"]}'
    --phase phase-02-sweep`. Scope remains governed by program text and
    `raw/scope-hosts.txt`.
10. `raw/mobile-handoff/import-manifest.json`, `raw/mobile-handoff/packages/`,
    `raw/mobile-handoff/seeds/`, and `raw/mobile-handoff-work.jsonl` when present.
    Every imported candidate is mandatory P02 work, not optional inspiration.
11. `sensitive/SENSITIVE-FINDINGS.md` - P01 (and any earlier phase) records
    secret references (never secret values), internal URLs, and anomaly signals here with the note
    "Phase 2 owns all of it." That handoff is real: every `UNTESTED` or
    `UNKNOWN`-access secret, key, or token becomes a `P01-SECRET-<n>` lead in
    `raw/leads.jsonl`, validated with the minimal liveness check in
    `ref-exposed-secrets-techniques.md`; a confirmed live credential gets a
    normal `REPORT-NN.md`. Internal endpoints and admin URLs become endpoint
    catalog candidates. Anomaly signals that imply a bug class (mass-assignment
    flags, other-user PII, guessable verification tokens) become leads under
    that class. Logged-but-never-tested is a drop, not a disposition.

## Captured request search and bounded replay

The staged `flow-replay.py` helper searches saved mitmproxy captures and replays
one selected request. Search and export redact credential headers. Replay is
explicit, host-scoped, does not follow redirects, and requires `--confirm` plus
`--include-sensitive`.

```bash
FLOW=""
if [ "$LIVE_A" = true ] && [ -r "$YOUR_BROWSER_FLOW_DIR/p${PROFILE_A}/current.flow" ]; then
  FLOW="$YOUR_BROWSER_FLOW_DIR/p${PROFILE_A}/current.flow"
elif [ "$LIVE_B" = true ] && [ -r "$YOUR_BROWSER_FLOW_DIR/p${PROFILE_B}/current.flow" ]; then
  FLOW="$YOUR_BROWSER_FLOW_DIR/p${PROFILE_B}/current.flow"
fi
if [ -n "$FLOW" ]; then
  python3 "$FLOW_REPLAY_HELPER" "$FLOW" list --scope-hosts "$SCOPE_HOSTS_FILE" \
    --method POST --path '/api/' --limit 40
  python3 "$FLOW_REPLAY_HELPER" "$FLOW" export --index <flow-index> \
    --scope-hosts "$SCOPE_HOSTS_FILE" --output "$R/responses/replay-request.json"
  python3 "$FLOW_REPLAY_HELPER" "$FLOW" replay --index <flow-index> \
    --include-sensitive --confirm --scope-hosts "$SCOPE_HOSTS_FILE" \
    --set-json '{"body":"<small reversible test body>"}' \
    --output "$R/responses/replay-result.json"
else
  echo "No lease-verified current mitm capture is available. Skip replay and record the capture-mode limitation."
fi
```

Treat replay output as sensitive evidence. Record the flow index, operation,
modifications, response, and any restored object state in the normal endpoint
event. Replay follows the two-account, researcher-owned-object, and reversible
state rules.

## Imported mobile hypothesis lane

Process every row returned by `python3 "$MOBILE_HANDOFF_HELPER" list`. Add one
`MOBILE-<candidate_id>` entry to `raw/leads.jsonl` before work and dedupe its
operations against normal coverage. Use the P01 identities, objects, endpoint
catalog, and account recipe. Do not create a separate run or fresh account ledger.

Each candidate must finish with exactly one result:

- `confirmed`: live evidence proves medium-or-higher impact. Write a normal
  sequential `reports/REPORT-NN.md`, preserve mobile origin in its provenance,
  and record the report path.
- `disproved`: controlled live evidence disproves the exact hypothesis.
- `partial`: bounded work completed, but a technical prerequisite or proof step
  remains unavailable.
- `blocked`: an external resource such as payment, KYC, SMS, enterprise access,
  or special account state prevented validation.

Record it immediately:

```bash
python3 "$MOBILE_HANDOFF_HELPER" record <candidate-id> <confirmed|disproved|partial|blocked> \
  --evidence raw/<existing-evidence-file> \
  --report reports/REPORT-NN.md \
  --note '<exact result or blocker>'
```

Omit `--report` unless status is `confirmed`. A terminal result always needs an
existing evidence file and exact note. Disproved mobile hypotheses do not enter
`reports/`, P06, or P07.

