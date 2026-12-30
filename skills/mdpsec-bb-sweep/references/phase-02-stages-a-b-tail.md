# Phase 2 detail — phase-02-stages-a-b-tail.md

Stage A controller lanes, bounded browser pre-pass, bidirectional matrix, Stage B subagent fan-out, lead ledger, and the disruptive tail.

Detail for `phase-02-sweep.md`, subordinate to the local safety override in `../SKILL.md` and standing user/system rules. Where anything here conflicts with that override, the override wins.

---

## Stage A: controller lanes, serial across browser state

You are the only actor allowed to navigate Phase 1 profiles. In a dual lane, use both `$CDP_A` and `$CDP_B`, but operate them deliberately and serially. Two profiles enable attacker and victim correlation; they do not authorize two agents to mutate the accounts concurrently.

**Dual lane:** A is clean control and attacker. B is victim, verification, and later disruptive-test identity. Finish every cross-account test before any action that could revoke B.

**Single lane:** use whichever auth file is valid. Run authenticated-versus-unauthenticated checks and reversible own-account tests. Cross-account classes are inapplicable, not silently degraded.

**Unauth lane:** acquire one clean profile and keep it leased for Phase 3 Closeout. Run DOM XSS, postMessage, open redirect confirmation, cache deception, and all applicable stateless work. Do not attempt account creation again and do not wait for access.

```bash
if [ "$IDENTITY_LANE" = "unauth" ]; then
  OWNER="${YOUR_LEASE_OWNER_PREFIX}:${YOUR_LEASE_CYCLE}:unauth"
  ACQ=$(python3 "$YOUR_HELPERS_ROOT/browser-lease.py" acquire \
    --owner "$OWNER" --role sweep-unauth --geo "${GEO:-}" --origins-file "$SCOPE_HOSTS_FILE")
  PROFILE_A=$(echo "$ACQ" | grep -oE '^[0-9]+' | head -1)
  [ -n "$PROFILE_A" ] || { echo "ERROR: no browser profile available for unauth Stage A"; exit 1; }
  CDP_A=$((YOUR_CDP_BASE_PORT + PROFILE_A))
  LIVE_A=true
  echo "unauth browser: p$PROFILE_A CDP=$CDP_A  (Closeout releases this lease)"
fi
```

### Bounded browser discovery pre-pass

Spend no more than 15 minutes and visit no more
than 10 routes. Use A only for discovery; leave B untouched for the
bidirectional and disruptive checks below.

Complete the controller-order baseline-health step below before starting this
pass. If A is not healthy, record the browser pass as partial and continue with
saved request evidence rather than trying to repair the account here.

The purpose is to find browser-reachable operations that the endpoint catalog
still lacks. This is not the deep browser hunt owned by P05.

Prioritize:

1. Main application navigation and dashboard.
2. Account, tenant, team, member, invitation, and role management.
3. Settings, security, MFA, SSO, OAuth, and session controls.
4. Billing, plan, entitlement, order, booking, and workflow transitions.
5. Upload, import, attachment, image, document, integration, webhook, export,
   and public-sharing entry points.

For each visited route, correlate the visible action with its underlying
request. Look specifically for client-only paywalls, role gates, MFA gates,
hidden routes, disabled controls, and parameters or object identifiers added by
JavaScript. Append every new in-scope request to the endpoint catalog and add
high-value operations to `raw/operation-candidates.jsonl`. Discovery is not a
verdict. Existing Stage A class checks own the controlled replay.

Before browsing, snapshot the current profile flow. Run the bounded route
driver against the already-authenticated A profile, or the clean unauthenticated
profile acquired above. Then diff the captured request set so P01 traffic is not
mistaken for new P02 discovery.

```bash
BROWSER_COVERAGE="$R/phase02-browser-coverage.jsonl"
BROWSER_ROUTES="$R/phase02-browser-routes.txt"
BROWSER_BEFORE="$R/phase02-browser-before.txt"
BROWSER_AFTER="$R/phase02-browser-after.txt"
BROWSER_NEW="$R/phase02-browser-new.txt"
: > "$BROWSER_COVERAGE"
: > "$BROWSER_ROUTES"
: > "$BROWSER_BEFORE"
: > "$BROWSER_AFTER"
: > "$BROWSER_NEW"

if [ "$LIVE_A" = true ] && [ "${PROFILE_A:-0}" -gt 0 ] 2>/dev/null \
   && curl -fsS "http://$YOUR_CDP_HOST:$CDP_A/json/version" >/dev/null 2>&1; then
  MD=$YOUR_MITMDUMP
  sudo -u "$YOUR_BROWSER_USER" "$MD" -nr "$YOUR_BROWSER_FLOW_DIR/p${PROFILE_A}/current.flow" \
    -s /dev/stdin <<'PY' | sort -u > "$BROWSER_BEFORE"
def response(flow):
    print(f'{flow.response.status_code} {flow.request.method} {flow.request.pretty_url}')
PY

  case "$TARGET" in wild.*) BROWSER_SURFACE=wildcard ;; *) BROWSER_SURFACE=specific ;; esac
  timeout 900 python3 "$YOUR_HELPERS_ROOT/browser-recon.py" drive \
    --cdp-port "$CDP_A" \
    --scope-hosts "$SCOPE_HOSTS_FILE" \
    --live-hosts "$R/live-hosts.txt" \
    --surface "$BROWSER_SURFACE" --apex "$APEX" \
    --routes-output "$BROWSER_ROUTES" \
    --min-routes 6 --max-routes 10 \
    --settle-seconds 3 --post-seconds 2 --captcha-timeout 15 || true

  sudo -u "$YOUR_BROWSER_USER" "$MD" -nr "$YOUR_BROWSER_FLOW_DIR/p${PROFILE_A}/current.flow" \
    -s /dev/stdin <<'PY' | sort -u > "$BROWSER_AFTER"
def response(flow):
    print(f'{flow.response.status_code} {flow.request.method} {flow.request.pretty_url}')
PY
  comm -13 "$BROWSER_BEFORE" "$BROWSER_AFTER" > "$BROWSER_NEW"

  while read -r code method url; do
    [ -z "$url" ] && continue
    "$EP" append --json "$(jq -nc --arg m "$method" --arg u "$url" \
      '{kind:"discover",method:$m,url:$u,source:"phase02-browser"}')"
    if [ "$code" -eq "$code" ] 2>/dev/null; then
      "$EP" append --json "$(jq -nc --arg m "$method" --arg u "$url" --argjson c "$code" \
        '{kind:"probe",method:$m,url:$u,identity:"browser",status:$c}')"
    fi
  done < "$BROWSER_NEW"

  python3 - "$BROWSER_ROUTES" "$BROWSER_COVERAGE" "$IDENTITY_LANE" <<'PY'
import json, sys
from datetime import datetime, timezone
from pathlib import Path
routes, output, lane = Path(sys.argv[1]), Path(sys.argv[2]), sys.argv[3]
now = datetime.now(timezone.utc).isoformat()
rows = []
for url in dict.fromkeys(line.strip() for line in routes.read_text(errors="replace").splitlines() if line.strip()):
    rows.append({"url": url, "surface": "bounded-route-walk", "auth_state": lane, "actions": ["navigate", "capture-requests"], "status": "mapped", "recorded_at": now})
if not rows:
    rows.append({"url": None, "surface": "bounded-route-walk", "auth_state": lane, "actions": [], "status": "partial", "reason": "no route completed or browser unavailable", "recorded_at": now})
output.write_text("".join(json.dumps(row, separators=(",", ":"), sort_keys=True) + "\n" for row in rows))
PY
else
  jq -nc --arg lane "$IDENTITY_LANE" \
    '{url:null,surface:"bounded-route-walk",auth_state:$lane,actions:[],status:"partial",reason:"live browser unavailable; continued with saved request evidence"}' \
    > "$BROWSER_COVERAGE"
fi

"$EP" rebuild
"$EP" stats
```

After the driver, inspect the mapped routes in Chrome. For each relevant menu,
form, or multi-step workflow, append one terminal ledger row with
`status: tested|mapped|partial|blocked`, the action taken, and the request shape
captured. Exercise at most one safe happy-path action per workflow during this
discovery pass. Do not submit irreversible actions. Upload surfaces come first.

Any newly exposed operation must enter the existing P02 eligibility and class
workflow before the phase can finish. The pre-pass does not replace IDOR,
workflow, entitlement, OAuth, DOM XSS, postMessage, CSRF, upload, or other
verdicts below.

Authenticated controller classes need live state, identity correlation, or ordered mutations. A subagent cannot own them. Work the catalog, not memory. Use `$EP pending --test idor`, `--test idor-x`, `--test workflow`, `--test session`, and `--test oauth`, intersected with eligibility. Prefer shapes whose `auth_states` show a successful identity and the top auth-only endpoints from the access contract.

### Controller order

1. **Baseline health.** Confirm each available identity still reaches one known authenticated page or API. Save request, status, identity, profile, and UTC time in `raw/identity-health-before.json`. A live CDP is useful but not required when copied auth still works.
2. **Nondestructive browser coverage.** Run DOM XSS, postMessage, OAuth observation, token leakage, cache behavior, UI-reachable access control, and auth-aware infrastructure without changing credentials or revoking sessions.
3. **Dual-identity access control.** Run the bidirectional matrix below when `IDENTITY_LANE=dual`.
4. **Reversible state changes.** First prove normal happy path for exact operation. Then run workflow, numeric, mass-assignment, method-swap, entitlement, upload UI, and second-order checks against test-owned data. Restore changed values where practical.
5. **Wait on disruptive work.** Logout, revocation, password or email change, reset completion, OTP or MFA attempt counters, resend limits, races, idempotency bursts, and scale checks belong to the tail after stateless agents return.

### Bidirectional cross-account matrix

Run this only when both `auth-a.json` and `auth-b.json` are authenticated. `PARTIAL` with two identities still runs it. `RICH` missing a second working identity does not pretend it ran.

Create `raw/identity-object-map.json` before replay by reconciling `raw/resource-graph.json` with live browser and API evidence. For every relevant object type, record at least one A-owned and one B-owned object ID, exact operation, ownership proof, parent or tenant relationship, current workflow state, and whether operation is read or write. Include tenant/account, primary business object, workflow instance, upload/attachment, invitation/member, subscription/order/booking/entitlement, and status transition whenever target exposes them. Do not stop after first convenient object type.

If required A or B object is missing, attempt smallest reversible happy-path creation first. Save happy-path request and response before any mutation. If prerequisite cannot be created, exact affected operations remain PARTIAL with gap. Missing child state is not DEAD and does not make workflow or business-logic class N/A when operation candidate exists.

For each eligible object operation:

1. Prove A can access A and B can access B as controls.
2. Replay B's object through A's identity.
3. Replay A's object through B's identity. This catches asymmetric tenant and role behavior.
4. Try unauthenticated replay when safe and relevant.
5. For writes, use a reversible marker, verify result from the owner's profile, then restore it. Never use deletion or an irreversible action as the first proof.
6. Record a separate `idor-x` test event per concrete operation and retain both attacker response and owner-side verification.

If one identity has saved auth but its browser is no longer live, use saved auth for request replay and the other available evidence for verification. Do not re-establish, restart, or relabel the held profile in this phase. Do not ask the user or wait. Record `partial` when owner-side verification cannot be completed.

When `IDENTITY_LANE` is `single` or `unauth`, keep object-reference operations in `idor-x-eligible.txt` and record one PARTIAL event per exact shape with `requires two authenticated test identities; available: <count>` plus existing discovery evidence. Only use empty eligibility and N/A when target has no cross-account object operation at all. Do not create cross-account events for unrelated shapes.

Upload surfaces run in reversible step 4 when present: profile picture, avatar, document, attachment, image, or import. Test oversize, MIME mismatch, `x.php.png`, traversal filename, SVG or HTML rendering, and EXIF. Server-side processing may go to Stage B only when the endpoint is isolated from shared account state.

## Stage B: fan-out to stateless subagents

Runs in every mode. Start it as soon as eligibility is built, then keep the controller lane moving. Parallelize by independence, not by matrix row count. Never spawn one subagent per row.

Cap concurrent background subagents at **3-4** (`$YOUR_REFERENCE_ROOT/ref-parallel-subagents.md`). Use four only when all four bundles have real independent work.

Use three or four work bundles, filtered to actual eligible shapes:

| Bundle | Good contents | Exclude |
|---|---|---|
| Exposure | public admin/debug, exposed config, information disclosure, bundle secrets | authenticated navigation or mutable account state |
| Infrastructure and protocol | DNS takeover, cloud storage, open backends, WebSockets, unauthenticated access | shared browser or cross-account work |
| Server-input A | SSRF, LFI, redirect, isolated upload processing | workflow, business logic, race, reset, logout, IDOR-X |
| Server-input B | SSTI, XXE, deserialization, JNDI, later opportunistic injection on distinct endpoints | workflow, business logic, race, reset, logout, IDOR-X |

One bundle may contain several independent leads. Queue every lead separately in `raw/leads.jsonl` before dispatch. A subagent returns one JSONL verdict per lead. Fewer than three bundles is correct when surface is small. Use four only when both server-input bundles contain independent eligible work; otherwise merge them.

### Subagent contract

Hand each one a fully specified bundle of independent leads. A vague brief comes back vague.

- exact URL, field, parameter
- the class to test and the `ref-<class>-techniques.md` to follow
- whether request is unauthenticated or uses an exact copied credential from `raw/auth-a.json` or `auth-b.json`
- the OAST URL if the class needs one

Rules for every subagent:

- **Never touch `$CDP_A`, `$CDP_B`, or any Phase 1 Chrome.** Use curl or scripts. Concurrent navigation corrupts controller state.
- Default to unauthenticated work. Pass copied auth only for an exact read-only request that cannot rotate tokens, revoke sessions, consume a one-time value, change account state, or trigger an availability counter.
- Never give the same authenticated identity to two active subagents. If authenticated work is not independent of controller state, keep it in Stage A.
- Never run login, OTP, MFA, reset, resend, race, idempotency, rate, or lockout checks. Controller tail owns them.
- **Never talk to the user.** No notify, no waiting for a human. Return a verdict and stop.
- **Never write `reports/`.** You assign report numbers and write the files; that keeps numbering sequential and dedup centralised.
- Open bash with `set +u`.
- Append your own `test` events to the catalog as you go. Concurrent appends are safe.
- Before returning verdict, run `export PHASE=phase-02-sweep; . $YOUR_HELPERS_ROOT/bin/provenance.sh; hunt_provenance >/dev/null` and return detected provider, model, effort, and phase. Do not infer them from briefing.

Return one object per lead as JSONL, and nothing else. A one-lead bundle returns one line:

```json
{"lead_id":"...","class":"ssrf","result":"confirmed|dead|partial|skipped","severity":"critical|high|medium|low|info|none",
 "endpoint":"METHOD URL","evidence":"raw/<path>","impact":"one line","note":"...",
 "determined_by":{"phase":"phase-02-sweep","provider":"...","model":"...","effort":"..."}}
```

Keep the subagent's transcript out of your context. Keep the verdict line.

### Lead ledger

Maintain `raw/leads.jsonl`, one line per lead, appended **before** spawning:

```json
{"id":"L07","surface":"webhook url field","url":"POST https://x/api/webhooks","class":"ssrf","status":"queued|dispatched|confirmed|partial|dead|skipped","agent":"","report":""}
```

You are the only one who knows every in-flight lead. Dedupe against the ledger before spawning a duplicate. On compaction, re-read it to recover state.

When a verdict returns, update that lead's existing ledger entry to its terminal status and add evidence/report fields before collecting another completed lead. Do not leave a completed subagent recorded as `dispatched`.

## Stage A tail: disruptive checks after normal coverage

Do not enter this section until all cross-account work is terminal and every stateless subagent has returned. This ordering preserves both identities for higher-value coverage. Closeout does not need a live B session. In dual lane, B becomes sacrificial after normal coverage and must be used for applicable reversible tail checks.

Route by identity lane:

- **Dual:** use B for logout, revocation, reset completion, email or password change, OTP or MFA counter checks, races, and idempotency. Keep A authenticated as clean control. Recheck A after each B-side test. Never skip an applicable B-side check to preserve B for closeout.
- **Single:** preserve the only identity. Run reversible logout and old-token replay last. Do not run generic failed-login, OTP, MFA, resend, reset, or lockout counting. A concrete bypass can be tested only with the bounded proof below.
- **Unauth:** authenticated disruptive work is not applicable. Pre-auth bypass checks remain low-volume and must not target anyone except the owned test identity named by Phase 1, if one exists.

Build applicable checklist before running anything: logout, access-token replay, refresh-token replay, protected-resource verification, revocation, `password-email-change`, `reset-completion`, OTP/MFA counters, resend, race, and idempotency. Each item must end as `completed`, `partial`, `not-applicable`, or `policy-excluded`, with reason and evidence. Dual lane always includes named `password-email-change` and `reset-completion` items. They may be not applicable only when surface is absent, policy excludes it, or concrete safety or prerequisite evidence blocks it. "Preserve account for closeout" is never a valid reason. A class being low priority does not make it not applicable.

For reportable session behavior, minimum sequence is: capture pre-logout protected-resource baseline and access/refresh token snapshot, perform normal logout, replay access token, replay refresh token, then request protected resource with any newly issued or replayed token. Missing refresh token is `not-applicable`; failure to capture or exercise one that exists is `partial`.

Use minimum proof:

- Race or duplicate processing starts with two concurrent requests against a reversible test-owned action. Increase only when first pair is ambiguous, with a hard ceiling of five requests.
- Identity-sensitive failure checks require a concrete bypass or ATO hypothesis. Use B only and stop after three invalid attempts, or one attempt before an advertised lockout threshold, whichever is lower.
- Do not rotate IPs, sessions, endpoint spelling, accounts, or custom headers to evade a counter. Do not use A after B reaches any stop signal.
- Do not repeatedly send email or SMS. One delivery proves trigger behavior. A second is allowed only when replay or counter reset is the exact hypothesis.

At first stop signal, preserve response and headers, mark affected matrix rows `partial` or `skipped`, and continue without that identity. Never wait for a cooldown. If B is lost, A remains available for remaining read-only work. If the single identity is lost, finish unauthenticated and stateless recording rather than blocking the phase.

Write tail record after section. Overall `completed` means every applicable required check has item status `completed`. Overall `partial` means any applicable item was skipped, blocked, unavailable, or ended at safety stop. Overall `not-applicable` means no account or no concrete disruptive hypothesis exists for every item. Overall `policy-excluded` means every otherwise-applicable item is explicitly excluded by program policy. Never write `completed` while reason says an applicable check did not run.

```bash
TAIL_STATUS="<completed|partial|not-applicable|policy-excluded>"
TAIL_REASON="<what ran, or exact reason none was applicable; include any stop signal>"
# Write `TAIL_CHECKS_JSON` as an array. Each item has name, applicable, status,
# reason, and evidence. Evidence is target-relative when traffic was sent.
TAIL_CHECKS_JSON='[{"name":"logout-token-replay","applicable":true,"status":"completed","reason":"access and refresh replay both tested","evidence":"raw/responses/session-logout-sequence.json"}]'
jq -n --arg lane "$IDENTITY_LANE" --arg status "$TAIL_STATUS" \
  --arg reason "$TAIL_REASON" --argjson checks "$TAIL_CHECKS_JSON" \
  --arg completed_at "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  '{identity_lane:$lane,status:$status,reason:$reason,checks:$checks,completed_at:$completed_at}' \
  > "$R/phase02-disruptive-tail.json"
```

