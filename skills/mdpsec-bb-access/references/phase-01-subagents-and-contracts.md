# Phase 1 detail: fork, subagents, walk

Open this when acquiring B or dispatching the walker/registrar. Setup shell,
recipe, and resource graph: [phase-01-templates-and-contracts.md](phase-01-templates-and-contracts.md).
Join and Step 10 contracts: [phase-01-join-and-contracts.md](phase-01-join-and-contracts.md).
Secret values never appear below: Secure Vault/manual takeover only.

## Fork: acquiring B (Step 7)

Acquire B only after A proves a route: primary provider → B in
`WINNING_GEO_A`; same-country alternate provider → fresh flow-capable profile
in the expected geo, then a fresh validated sticky exit in A's winning
country; social → skip native retries A proved ineffective, prepare the next
unused social identity; platform alias → fresh profile in A's winning native
geo/provider with B's distinct alias, never A's. Dispatch both subagents in
one message after preparation. A social-login A is CDP-only, so its walker
produces route coverage without mitm evidence; the registrar owns B acquisition
retries and can start from no pre-acquired B profile when A's route is social.

```bash
OWNER_B="${YOUR_LEASE_OWNER_PREFIX}:${YOUR_LEASE_CYCLE}:profile-b"
if [ "${WINNING_CAPTURE_MODE_A:-mitm}" = "mitm" ]; then
  if [ "${WINNING_PROVIDER_A:-<YOUR_PROXY_PROVIDER>}" = "<YOUR_ALTERNATE_PROXY_PROVIDER>" ]; then
    B_START_GEO="${GEO:-}"
  else
    B_START_GEO="${WINNING_GEO_A:-${GEO:-}}"
  fi
  ACQ_B=$(python3 "$YOUR_HELPERS_ROOT/browser-lease.py" acquire \
    --owner "$OWNER_B" --role access-b --geo "$B_START_GEO" \
    --origins-file "$SCOPE_HOSTS_FILE")
  PROFILE_B=$(echo "$ACQ_B" | grep -oE '^[0-9]+' | head -1)
  [ -n "$PROFILE_B" ] || { echo "WARN: B pass 1 unavailable; registrar continues remaining conditions"; }
  if [ -n "$PROFILE_B" ]; then
    CDP_B=$((YOUR_CDP_BASE_PORT + PROFILE_B)); MITM_B=$((YOUR_MITM_BASE_PORT + PROFILE_B))
    if [ "${WINNING_PROVIDER_A:-<YOUR_PROXY_PROVIDER>}" = "<YOUR_ALTERNATE_PROXY_PROVIDER>" ]; then
      sudo -u "$YOUR_BROWSER_USER" $YOUR_BROWSER_PROFILE_COMMAND country "$PROFILE_B" "$WINNING_GEO_A"
    fi
  fi
else
  PROFILE_B=""; CDP_B=""; MITM_B=""
fi
```

Rules for both subagents: neither talks to the user (no notify, no waiting);
neither writes a shared file (run-local accounts ledger and sensitive findings
are orchestrator-only); distinct lease owners (registrar `...:profile-b*`,
walker inherits p{PROFILE_A} and never acquires); open bash with `set +u` and
the `: "${VAR:=}"` defaults needed, because subagents do not inherit the
orchestrator shell and `set -u` aborts on the first unset reference; return a
JSON verdict as the final message, nothing else. Substitute literal values for
every `$VAR` before dispatching — subagents get text, not your shell.

### Walker prompt

> You are walking an already-authenticated Chrome profile for target
> `$TARGET`. Do not register anything, do not log out, do not submit forms, do
> not click destructive buttons. Do not acquire a browser profile; you inherit
> one. Start any bash with `set +u`. Set literal values first:
> `export BASE="$BASE" TARGET="$TARGET" APEX="$APEX"`,
> `export PROFILE_A=$PROFILE_A CDP_A=$CDP_A`,
> `export EP=$YOUR_HELPERS_ROOT/bin/endpoints HELP="$HELP" SCOPE_HOSTS_FILE="$SCOPE_HOSTS_FILE"`.
>
> 1. Dump auth state: `python3 $HELP/dump-auth.py $CDP_A a $YOUR_TARGET_ROOT/raw/auth-a.json $SCOPE_HOSTS_FILE`.
>    If it reports `authenticated=false` but cookies exist, inspect the JSON;
>    a concrete credential cookie/storage key means A is authenticated — say
>    so in your note.
> 2. Build `raw/route-manifest-candidates.txt`, one absolute in-scope browser
>    route per line, from SPA route tables, menu/navigation links,
>    authenticated JS route strings, source maps, and `raw/resource-graph.json`
>    routes. Locale variants/manual extras go to `raw/prewalk-extra.txt`. No
>    API POST/PUT/PATCH/DELETE URLs in browser route files.
> 3. Run `bash $HELP/walk.sh`. It builds the URL union, adaptively follows
>    visible in-scope menu links, and writes navigation evidence to
>    `raw/auth-route-coverage.jsonl`. Flow-capable profiles also mine traffic
>    capture, extract auth-only JS chunks/source maps, collapse shapes, and
>    run method probes. CDP-only social profiles:
>    `capture_mode=cdp-only-native-tls`, traffic counts zero, never presented
>    as full authenticated coverage.
> 4. If `new_js_n` > 10, spawn a nested JS-analysis subagent over
>    `raw/js/authwalk-*.js` (secrets, endpoints, internal hosts, admin URLs,
>    role constants) writing `raw/js-analysis-authwalk.txt`. Report secret
>    locations/types only, never values.
> 5. Read `raw/recon-endpoints-auth-only.txt`, `raw/auth-route-coverage.jsonl`,
>    `raw/operation-candidates.jsonl`. Append newly observed authenticated
>    operations with source `auth-js`, `browser`, or `mitm`; never replace
>    Phase 0 records. Every appended candidate includes canonical Phase 02
>    `classes`; high-value candidates need at least one. Pick 5–10 strongest
>    for `top_auth_only`.
>
> Return exactly, counts copied from `raw/walk-counts.json`:
> `{"role":"walker","status":"ok|thin|failed","auth_a_ok":bool,"prewalk_n":int,"route_pending_n":int,"unauth_n":int,"authwalk_n":int,"merged_n":int,"auth_only_n":int,"new_js_n":int,"new_maps_n":int,"top_auth_only":["METHOD URL",...],"anomalies":["..."],"note":"..."}`
> `status` is `thin` if `auth_only_n` < 20; `note` says which cause:
> **dead auth** (prewalk log all redirecting to `/login`) or **un-provisioned
> surface** (few routes existed). The orchestrator acts differently on each.

### Registrar prompt

> You are establishing account B for target `$TARGET` by replaying a
> known-good recipe. Read `hunt/account-creation-process.md` first, follow it
> exactly, do not repeat its failed approaches. Start any bash with `set +u`.
> **Mode: REGISTER_OR_IDENTITY_FALLBACK.** New run-unique identity; prior
> target-account reuse forbidden. Social identities only after the native
> ladder, or immediately when A proved native exhausted and social worked. A
> fresh matching platform alias only after catch-alls and applicable social
> identities are exhausted, or immediately when A proved that path. Inputs:
> `BASE`, `TARGET`, initial profile `p$PROFILE_B` when present, `CDP_B`,
> `MITM_B`, helpers `$HELP`, scope hosts, identity `$B_FIRST $B_LAST`,
> `$ACCT_B_EMAIL`, `$PHONE_B`, DOB `$DOB`, password from Secure Vault/manual
> entry (never in this prompt), A's `WINNING_GEO_A/WINNING_PROVIDER_A/WINNING_CAPTURE_MODE_A`
> as the starting condition, and the recipe's attempted social-profile list.
>
> 1. Establish B via CDP on `$CDP_B`, following the recipe page sequence.
> 2. Up to 5 distinct approved native profiles: pass 1 A's exact geo/provider,
>    pass 2 fresh IP same condition, pass 3 alternate geo if not
>    country-locked, pass 4 provider change (same-country sticky if locked,
>    else untried geo), pass 5 most promising condition fresh exit/untried
>    validated condition. Warm-browse before changed-egress passes. Record
>    diagnostics before each pass. After each confirmed unauthenticated
>    failure, save evidence and release that exact lease
>    (`browser-lease.py release --profile N --owner OWNER --role access-b-failed-pass-N`).
>    Never release authenticated/uncertain state.
> 2a. Mandatory SMS: approved inventory order and caps in
>    [phase-01-browser-captcha-sms-mfa.md](phase-01-browser-captcha-sms-mfa.md);
>    cancel site-rejected numbers immediately; block after 580s without SMS;
>    record quote/order/cleanup.
> 3. Five native passes failed + visible supported social sign-in: unused
>    social identities via `browser-lease.py prepare-social`, provider cookies
>    preserved, target-origin state only cleared, never A's or an attempted
>    identity, release each failed lease after diagnostics, exhaust distinct
>    identities before the alias. A proved social → start B with the next
>    unused social identity.
> 3a. Then one final native signup with B's fresh matching platform alias
>    (HackerOne/Bugcrowd domain matching the platform only), forwarded mail at
>    `$YOUR_FORWARDED_INBOX` filtered by subject+timestamp, fresh flow-capable
>    profile at the most promising native condition, no ladder restart. A
>    proved alias → use it directly for B on a distinct profile.
> 4. Mandatory MFA: enroll B's own factor per the MFA contract, capture
>    reusable material into the Secure Vault before confirmation, verify one
>    locally generated TOTP when applicable, never reuse A's factor, never
>    echo secret values in prose or `raw/`.
> 5. Provision B's own equivalents for every `b_equivalent_required` object in
>    `raw/resource-graph.json` per recipe; append B IDs/ownership evidence to
>    your own `raw/resource-graph-b.json`; never share A's object; record exact
>    child gaps and continue.
> 6. Dump auth: `python3 $HELP/dump-auth.py $CDP_B b $YOUR_TARGET_ROOT/raw/auth-b.json $SCOPE_HOSTS_FILE`.
>
> **No user channel.** Never wait for a human, poll a captcha indefinitely, or
> fire notify. Blocked only after the approved native conditions, applicable
> unused social identities, and matching alias, or immediately for a truly
> non-bypassable KYC/payment/invite/scope/required-value wall.
>
> Return exactly:
> `{"role":"registrar","status":"ok|blocked","auth_b_ok":bool,"profile_b":int,"profile_b_owner":"exact lease owner","auth_method":"native|google|platform-alias","target_account_state":"new|existing|unknown","capture_mode":"mitm|cdp-only-native-tls","mfa_method":"none|email-otp|sms-otp|totp|push|passkey|webauthn|vendor","mfa_destination":"researcher-owned destination, enrolled profile, or not-applicable","mfa_secret_saved_in_vault":bool,"recovery_code_count":int,"mfa_relogin_verified":bool,"mfa_reusable":bool,"primary_resource_b":"...","blocker":"...","failure_class":"profile-ip|proxy-provider|geo|deterministic|captcha|anti-bot|none","attempts":[{"pass":"1|2|3|4|5|social-pN|platform-alias","profile":N,"owner":"exact lease owner","egress":"us-ws","outcome":"fail","signature":"...","released":true}],"anomalies":["..."],"note":"..."}`

## What the walk does (Step 8 reference)

`$HELP/walk.sh` is the canonical executable; do not copy or rewrite helper
source. `recon-endpoints-merged.txt` is the canonical endpoint list Phase 2
reads.

| Stage | Does | Writes |
|---|---|---|
| 1 | Pre-walk URL union: standard SPA paths, caller extras, SPA/JS route-manifest candidates, browser-safe GET operation candidates, resource-graph routes, UI-shaped Phase 0 GETs, sibling roots; deduped, priority preserved | `raw/prewalk-urls.txt`, `raw/route-manifest-candidates.txt` |
| 2 | CDP drive via `prewalk.py`, 4s/URL, follows newly visible in-scope menu links within hard cap; records requested/final URL, outcome, title, profile, evidence; mitm captures cascade | `raw/prewalk-logs/prewalk-a.log`, `raw/auth-route-coverage.jsonl` |
| 3 | Mines mitm flow for endpoints/status, merges Phase 0 unauth list, diffs auth-only surface, appends `discover`+`probe` catalog events, rebuilds tier-1 hosts | `raw/recon-endpoints-authwalk-a.txt`, `raw/recon-endpoints-authwalk-status.txt`, `raw/recon-endpoints-merged.txt`, `raw/recon-endpoints-auth-only.txt`, `raw/tier1-hosts.txt` |
| 4 | Pulls auth-only JS chunks (diffed vs Phase 0) plus source maps | `raw/js-urls-authwalk.txt`, `raw/js/authwalk-*.js[.map]`, `raw/source-maps-authwalk.txt` |
| 5 | Collapses merged endpoints to shapes (ids, uuids, hashes, JWTs, tx/eth addresses) | `raw/recon-shapes-merged.txt` |
| 6 | OPTIONS probe over up to 300 unique shape-roots, 10-way parallel, recording `Allow:`/`Access-Control-Allow-Methods` as `method-probe` events (~2–3 min; serial would be up to 25 min, the long pole in the fork) | `raw/options-probe-urls.txt` |
| 7 | Emits every count as JSON so the walker verdict is mechanical | `raw/walk-counts.json` |

