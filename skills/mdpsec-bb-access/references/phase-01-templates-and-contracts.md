# Phase 1 detail: setup shell, recipe, resource graph

Open this when running the setup/pre-flight shell or writing the account
recipe or resource graph. Fork/subagents:
[phase-01-subagents-and-contracts.md](phase-01-subagents-and-contracts.md);
join/Step 10: [phase-01-join-and-contracts.md](phase-01-join-and-contracts.md). Secret values never appear in any template
below: passwords, cookies, tokens, TOTP seeds, and recovery codes live in the
Secure Vault or manual takeover (local safety override in
[../SKILL.md](../SKILL.md)); files record labels, locations, counts, and
evidence paths only.

## Setup shell

```bash
set +u
: "${ACCESS_MODE:=UNAUTH}"
: "${PROFILE_A:=}" "${PROFILE_B:=}" "${CDP_A:=}" "${CDP_B:=}"
: "${MFA_METHOD_A:=none}" "${MFA_METHOD_B:=none}"
: "${MFA_DESTINATION_A:=not-applicable}" "${MFA_DESTINATION_B:=not-applicable}"
# TOTP seeds / recovery codes: Secure Vault only; never shell literals in files.
: "${YOUR_WORKSPACE_ROOT:?runner did not provide isolated workspace}"
: "${YOUR_TARGET_ROOT:?runner did not provide target root}"
: "${YOUR_ACCOUNTS_FILE:?runner did not provide run account ledger}"
: "${YOUR_HELPERS_ROOT:?runner did not provide frozen helpers}"
[ "$YOUR_TARGET_ROOT" = "$YOUR_WORKSPACE_ROOT" ] || { echo "ERROR: isolated target root mismatch"; exit 1; }
BASE="$YOUR_WORKSPACE_ROOT"
cd "$YOUR_WORKSPACE_ROOT"
TARGET="{{target_norm}}"
APEX="$TARGET"; APEX="${APEX#wild.}"
# $TARGET is the folder identifier; for wildcard scopes (wild.X) it is NOT
# DNS-resolvable. Use $APEX for tooling that needs the bare apex domain.
mkdir -p "$YOUR_TARGET_ROOT"/{hunt,raw/{responses,prewalk-logs},sensitive}
export PHASE=phase-01-access
EP=$YOUR_HELPERS_ROOT/bin/endpoints
cd "$YOUR_TARGET_ROOT"
SCOPE_HOSTS_FILE="$YOUR_TARGET_ROOT/raw/scope-hosts.txt"
HELP=$YOUR_HELPERS_ROOT/phase-01-access
OP_CANDIDATE_HELPER=$YOUR_HELPERS_ROOT/operation-candidates.py
THREAT_MODEL_HELPER=$YOUR_HELPERS_ROOT/threat-model.py
RESOURCE_GRAPH_VALIDATOR="$HELP/validate-resource-graph.py"
for helper in dump-auth.py prewalk.py walk.sh validate-resource-graph.py captcha-fallback.py your-sms-helper.py; do
  [ -r "$HELP/$helper" ] || { echo "ERROR: missing public workflow Phase 01 helper: $HELP/$helper"; exit 1; }
done
[ -r "$OP_CANDIDATE_HELPER" ] || { echo "ERROR: missing public workflow operation candidate helper"; exit 1; }
[ -r "$THREAT_MODEL_HELPER" ] || { echo "ERROR: missing public workflow threat model helper"; exit 1; }
# Record exact helper revisions without copying source into the prompt.
sha256sum "$HELP/dump-auth.py" "$HELP/prewalk.py" "$HELP/walk.sh" \
  "$RESOURCE_GRAPH_VALIDATOR" "$HELP/captcha-fallback.py" "$HELP/your-sms-helper.py" \
  "$OP_CANDIDATE_HELPER" "$THREAT_MODEL_HELPER" \
  > "$YOUR_TARGET_ROOT/raw/phase01-helper-sha256.txt"
cat "$YOUR_TARGET_ROOT/raw/phase01-helper-sha256.txt"
```

Both subagents need readable script files because they do not inherit
orchestrator shell functions; helper source stays outside the generated prompt
and is referenced through `$HELP`. Phase tracking, when a runner exists (skip
otherwise): `$YOUR_HUNT_BIN/hunt-phase-event start '{{platform}}' '{{handle}}'
'{{target_norm}}' phase-01-access true` before anything else, and the same
command with `finish` at the end, after `$EP rebuild` and `$EP stats`.

## Pre-flight (Step 1)

```bash
sudo -u "$YOUR_BROWSER_USER" $YOUR_BROWSER_PROFILE_COMMAND list
cat "$YOUR_ACCOUNTS_FILE"
READ_KEY="$($YOUR_EMAIL_API_KEY_COMMAND)"
[ -n "$READ_KEY" ] || { echo "ERROR: email API key unavailable"; exit 1; }
curl -s -H "X-Api-Key: $READ_KEY" \
  "https://<EMAIL_API_HOST>/emails?to=health-check@<CATCH_ALL_DOMAIN_1>&limit=1" \
  -o /dev/null -w "%{http_code}\n"
# Expect 200. If not, email is down; flag and proceed without verification polling.
SUPPLIED_CREDENTIALS="$YOUR_TARGET_ROOT/sensitive/platform-supplied-credentials.json"
CREDENTIAL_STATUS="$YOUR_TARGET_ROOT/sensitive/platform-credential-status.json"
if [ -s "$CREDENTIAL_STATUS" ]; then
  # instruction / inquiry_description are non-secret program text and often
  # carry the real grant, including a required researcher email domain.
  jq '{source,platform,program_handle,state,claimed_value_count,instruction,
       assets:[.assets[]|{scope_id,identifier,available,claimed_by_you,
         inquiry_description,request_pending,requested_aliases,
         request_submitted_at}]}' "$CREDENTIAL_STATUS"
fi
if [ -s "$SUPPLIED_CREDENTIALS" ]; then
  jq -e '.credentials.claimed | type == "array" and length > 0 and
    all(.[]; (.value | type == "string" and length > 0))' \
    "$SUPPLIED_CREDENTIALS" >/dev/null \
    || { echo "ERROR: malformed platform-supplied credential inventory"; exit 1; }
  jq '{source,platform,program_handle,
       claimed_count:(.credentials.claimed|length),
       credential_sets:[.credentials.claimed[]|(.bucket_name // .bucketName // "unlabelled")]}' \
    "$SUPPLIED_CREDENTIALS"
fi
```

Supplied-credential handling itself is in
[phase-01-identity-ladders.md](phase-01-identity-ladders.md).

## Account recipe template (Step 5)

Write `hunt/account-creation-process.md` immediately after A succeeds, while
detail is fresh. Operational, not prose: B follows it without re-deriving
anything. Provisioning and Resource graph stay blank at Step 5 and are filled
at Step 6; B cannot provision without them.

```markdown
# Account creation process, $TARGET
Date: {date}
Derived from: Account A, profile p{PROFILE_A}, pass {N}

## Working configuration
- Registration URL: {REG_URL}
- Account email policy: {catchall / google / platform-alias}
- Catch-all domain: {<CATCH_ALL_DOMAIN_1..4> / not-applicable}
- Platform alias: {exact unique alias / not-used}
- Email policy reason: identity ladder outcome; rejected catch-all, Google,
  and platform-alias diagnostics
- Inbox query: {exact catch-all address / $YOUR_FORWARDED_INBOX / social recovery}
- Functional auth/account sibling (in raw/scope-hosts.txt): {host, role, evidence; or none}
- Geo: {us/gb/...}  Egress mode: {us-ws / gb-sticky / ...}
- Winning profile: p{PROFILE_A} (native pass {N} of 5, social, or platform-alias)
- Stealth setting required: {default webrtc-only / off}
- Capture: {traffic capture for native signup / CDP-only native TLS for social}

## Page sequence
1. {URL} - {what is on it}
   - fields: {name/id/selector} <- {value shape, e.g. "first name"}
   - React prototype-setter needed: {yes/no}
   - submit: {selector or action}
   - what indicates success: {text, redirect, status}
2. {URL} - ...

## Captcha
- Provider: {recaptcha / hCaptcha / Turnstile / Cloudflare / GeeTest / none}
- Version and frame host: {e.g. hCaptcha custom host; GeeTest v3/v4}
- Appeared at: {step}; cleared by: {manual / approved solver ~Ns / not cleared}
- Evidence: {recognition request seen / none; final token length; challenge text}
- Token API fallback: {n/a / not attempted / injected+accepted / injected+rejected status}

## Verification
- Type: {email / SMS / none}; address or number used: {value}
- Poll: {exact endpoint and link/OTP extraction}; typical delay: {seconds}

## MFA
- Required for: {signup / onboarding / login / product access / optional / none}
- Method: {none / email-otp / sms-otp / totp / push / passkey / webauthn / vendor}
- Enrollment steps: {ordered, enough for B to enroll its own distinct factor}
- Destination or enrolled device/profile: {researcher-owned / profile / n/a}
- TOTP secret saved in Secure Vault: {yes / no / n/a; never the secret here}
- Recovery codes saved in Secure Vault: {count / none issued / n/a; never values}
- Re-login verified with saved factor: {yes / no and reason}

## Success signal
- Final authed URL: {url}; session credential: {cookie name / storage key / header name}

## Provisioning
- Primary resource required: {yes/no}; steps to create it: {ordered, or "none"}

## Resource graph
For every relevant type: creation steps, owner field, ID location, reversible
cleanup, whether B can create an equivalent.
- Tenant/account: {...}
- Primary business object: {...}
- Workflow instance and status transition: {...}
- Upload or attachment: {...}
- Invitation or member: {...}
- Subscription, order, booking, or entitlement: {...}

## What did NOT work
| Pass | Profile | Egress | Failure | Released | Interpretation |
|------|---------|--------|---------|----------|----------------|
| 1 | pN | us-ws | {exact error} | {yes/no + reason} | {profile-specific / geo / deterministic} |
Do not repeat these. If a listed approach is the only one left, return blocked.
```

## Resource graph (Step 6)

Build `raw/resource-graph.json` from menu routes,
`raw/operation-candidates.jsonl`, browser traffic, and onboarding objects.
Category list and `usable`/`gap`/`not-exposed` definitions: main file Step 6.
Shape:

```json
{
  "schema_version":1, "access_mode":"PARTIAL",
  "generated_at":"2026-01-01T00:00:00Z",
  "assessed_categories":[
    {"category":"primary-business-object","status":"usable","reason":"owned patient created","evidence":["raw/responses/patient-a.json"]},
    {"category":"workflow-instance","status":"gap","reason":"creation prerequisite unavailable","evidence":["raw/responses/journey-list.json"]}],
  "objects":[
    {"category":"primary-business-object","type":"patient","owner":"A","id":"patient-7341","parent_id":"tenant-82","endpoint":"POST https://target/api/patients","ownership_evidence":["raw/responses/patient-a.json"],"state":"created","reversible":true,"b_equivalent_required":true}],
  "gaps":[
    {"category":"workflow-instance","type":"journey","reason":"creation requires unavailable prerequisite","evidence":["raw/responses/journey-list.json"],"phase02_effect":"PARTIAL for workflow and object-access checks"}]
}
```

Preserve provisioned resource state: type, tier, region, resource ID, owner
identity, parent ID, console URL, creation endpoint, current state, displayed
trial-credit limit/expiry (`PRIMARY_RESOURCE_A`). Provisioning that requires
payment, a card, KYC, a sales call, or a paid contract sets
`PROVISION_BLOCKED_A` with the exact reason; still fork, and the mode resolves
to PARTIAL or UNAUTH at Step 9.

