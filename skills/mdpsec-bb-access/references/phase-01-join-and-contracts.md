# Phase 1 detail: join and Step 10 contracts

Open this when joining walker/registrar verdicts or writing the Step 10
shared files. Fork/subagent prompts: [phase-01-subagents-and-contracts.md](phase-01-subagents-and-contracts.md).
Secret values never appear below: Secure Vault/manual takeover only (local
safety override in [../SKILL.md](../SKILL.md)); files record labels,
locations, counts, and evidence paths only.

## Join (Step 9 mechanics)

Merge `raw/resource-graph-b.json` into canonical `raw/resource-graph.json`:
one object per `(type, owner, id)`, both ownership-evidence paths preserved,
every gap retained; never convert a registrar gap into absence of relevance.
Validate and seed the expanded operation ledger (fails if authenticated
additions omit canonical classes or duplicate a `(method, url, operation)`
record), then rebuild the catalog:

```bash
python3 "$OP_CANDIDATE_HELPER" "$YOUR_TARGET_ROOT" seed || exit 1
$EP rebuild
```

Verify every failed B attempt has `released=true` unless its note says
authenticated/uncertain state required holding it. Rebind B to the returned
`profile_b`, `profile_b_owner`, `auth_method`, `target_account_state`,
`capture_mode`, and MFA fields; set `PROFILE_B/OWNER_B/MFA_METHOD_B/MFA_DESTINATION_B`
to the returned literals and recompute `CDP_B/MITM_B`. A retry may have won on
a different slot, or B may have started with no pre-acquired profile (social/
alias A). Do not release an already-released initial lease again. Contracts
name the winning slot, auth method, target-account state, capture mode, and
reusable-MFA state.

Re-derive state from disk first — subagents ran in their own shells and your
variables are stale or unset; never compute the mode from shell state you did
not set yourself:

```bash
R=$YOUR_TARGET_ROOT/raw
AUTH_A_OK=$(jq -r '.authenticated // false' $R/auth-a.json 2>/dev/null || echo false)
AUTH_B_OK=$(jq -r '.authenticated // false' $R/auth-b.json 2>/dev/null || echo false)
AUTH_ONLY_N=$(wc -l < $R/recon-endpoints-auth-only.txt 2>/dev/null || echo 0)
[ -s $R/walk-counts.json ] && cat $R/walk-counts.json
echo "A=$AUTH_A_OK B=$AUTH_B_OK auth_only=$AUTH_ONLY_N"
```

`dump-auth.py` uses credential-name heuristics. If a subagent returned
`auth_a_ok/auth_b_ok=true` naming a concrete working session cookie or storage
credential but the JSON says `authenticated=false`, correct the JSON to
`authenticated=true`, add `authentication_basis` naming the credential (name
only, never value), and rerun the block. Never override on a successful-looking
page or a CSRF cookie alone. If A exhausted its ladders at Step 4 and no fork
happened, false/0 is correct: UNAUTH.

Thin walker: dead auth (all requests redirect to `/login`) → check
`auth-a.json`, re-login via recipe, re-dispatch walker once, still dead →
PARTIAL/UNAUTH automatically. Un-provisioned surface → one bounded
provisioning repair, re-dispatch once, still thin → PARTIAL. Native-TLS social
capture → keep the account, do not re-dispatch expecting a `.flow`, at most
PARTIAL unless independent evidence proves the small app fully covered.

CAPTCHA intervention message (only under the main file's conditions; one
message, then wait):

```text
ACCESS CAPTCHA BLOCKED. Human challenge remains actionable.
Account: {A or B} on pN
Challenge: {vendor, version, iframe host, visible state}
Automated attempts: {approved paths exhausted}
Failure class: {captcha | anti-bot}
Open your browser handoff interface for profile pN and solve the visible
challenge. Reply `done` so I can capture and re-derive access. Reply `skip` if
the challenge cannot be solved; I will automatically finish PARTIAL or UNAUTH.
Do not expose a shared remote-desktop port. Do not retry or poll while waiting.
```

`done` → rerun `dump-auth.py` on the affected profile, then the state block.
`skip` → choose PARTIAL/UNAUTH from actual state, continue to Step 10. Mode is
computed from outcomes, not reply text. Runner form of the same wait:
`$YOUR_HUNT_BIN/hunt-intervention wait --platform '{{platform}}' --handle
'{{handle}}' --target '{{target_norm}}' --phase phase-01-access --title
'Access blocked | <cause and profiles, max 120 chars>' --action '<one concrete
next step, max 120 chars>'` — compact fields, outcome+evidence title, no
greeting, no repeated target, no orchestration URL. One reply does not mean
resolved; discuss while paused; run `hunt-intervention continue` immediately
before resuming tools, which starts a fresh hard-timeout window. Still failing
→ PARTIAL/UNAUTH, no second intervention round for the same challenge.

## Step 10 shared files

Mode formula (override only with a stated reason — a genuinely small app can
be RICH under 20 auth-only endpoints; a large one at 15 is a thin capture):

```bash
ACCESS_MODE=UNAUTH
if [ "$AUTH_A_OK" = "true" ] || [ "$AUTH_B_OK" = "true" ]; then
  if [ "${AUTH_ONLY_N:-0}" -ge 20 ] && [ "$AUTH_A_OK" = "true" ] && [ "$AUTH_B_OK" = "true" ] \
     && [ "${WINNING_CAPTURE_MODE_A:-mitm}" = "mitm" ]; then
    ACCESS_MODE=RICH
  else
    ACCESS_MODE=PARTIAL
  fi
fi
echo "ACCESS_MODE=$ACCESS_MODE  (A=$AUTH_A_OK B=$AUTH_B_OK auth_only=${AUTH_ONLY_N:-0})"
```

The orchestrator writes all shared files; subagents wrote none. Append, never
overwrite. Substitute literals — a saved `{PROFILE_A}` is a bug because the
next phase reads it expecting a number. Lowercase `{placeholders}` in the
contract are walker-verdict fields (mirrored in `raw/walk-counts.json`);
uppercase are shell values. Leave no placeholder text in saved files.

Account entry shape (entry format per `$YOUR_HELPERS_ROOT/report-format.md`
§2), once per account with A/B values; no secret values:

```markdown
### [PHASE-01] Test Account A
- **Type**: Test Account + Auth Token
- **Name**: {A_FIRST} {A_LAST}
- **Email**: {ACCT_A_EMAIL}
- **Password**: in Secure Vault / manual takeover (never in this file)
- **MFA method**: {MFA_METHOD_A}
- **MFA destination / enrolled factor**: {MFA_DESTINATION_A}
- **TOTP secret**: in Secure Vault / not-applicable
- **Recovery codes**: {count} in Secure Vault / none-issued / not-applicable
- **MFA re-login verified**: {yes / no; if no, exact limitation}
- **Login URL**: {auth-a.json post_login_url}
- **Registration URL**: {REG_URL}
- **Auth token / cookie**: {e.g. "session_id cookie + JWT in localStorage 'auth_token'" — names only}
- **Token location**: cookie | Authorization header | localStorage key | etc.
- **Browser profile**: p{PROFILE_A} (CDP $YOUR_CDP_HOST:{CDP_A}, capture proxy $YOUR_MITM_HOST:{MITM_A})
- **Primary resource**: {PRIMARY_RESOURCE_A}
- **Service**: $TARGET
- **Status**: CONFIRMED VALID
- **Access**: Standard user
- **Notes**: Profile held; do not release until the close-out phase.
```

Accounts ledger (`$YOUR_ACCOUNTS_FILE`), confirmed rows only, `Browser
Profile` is `-` if none held:

```text
| {target} | {REG_URL} | {login URL} | {ACCT_A_EMAIL} | vault | {ids + name; MFA method; secret location; owned email/SMS destination or enrolled factor} | p{PROFILE_A} | {standard role; MFA reusable / MFA session-only} |
| {target} | {REG_URL} | {login URL} | {ACCT_B_EMAIL} | vault | {same, B values} | p{PROFILE_B} | {standard role; MFA reusable / MFA session-only} |
```

Contract `hunt/phase-01-access.md`:

```markdown
# Phase 1: Access, $TARGET
Date: {date}

## ACCESS MODE
{RICH | PARTIAL | UNAUTH}
Phase 2 routes on this value. None of the three stop the target.

## Accounts
| Label | Name | Email | Password | Profile | CDP | mitm | Auth Token Location | Primary resource |
|---|---|---|---|---|---|---|---|---|
| A | {A_FIRST} {A_LAST} | {ACCT_A_EMAIL} | vault | p{PROFILE_A} | $YOUR_CDP_HOST:{CDP_A} | $YOUR_MITM_HOST:{MITM_A} | {cookie/Bearer/localStorage} | {PRIMARY_RESOURCE_A} |
| B | {B_FIRST} {B_LAST} | {ACCT_B_EMAIL} | vault | p{PROFILE_B} | $YOUR_CDP_HOST:{CDP_B} | $YOUR_MITM_HOST:{MITM_B} | {same} | {PRIMARY_RESOURCE_B} |
Both accounts should have their own equivalents for each cross-tenant-relevant
object type. Missing equivalent: name the exact gap; relevant Phase 2 work is
PARTIAL until the prerequisite exists, not DEAD or N/A.

## MFA access
| Label | Method | Destination or factor | TOTP secret | Recovery codes | Re-login verified | Reusable |
|---|---|---|---|---|---|---|
| A | {MFA_METHOD_A} | {MFA_DESTINATION_A} | vault / n/a | {count} vault / none-issued | {yes/no} | {yes/no; session-only reason} |
| B | {MFA_METHOD_B} | {MFA_DESTINATION_B} | vault / n/a | {count} vault / none-issued | {yes/no} | {yes/no; session-only reason} |
Never copy A's factor into B's row. Never write a transient one-time code here.

## Recipe
hunt/account-creation-process.md holds the working page sequence, captcha and
verification path, winning geo/profile, and failed approaches.

## Auth flow observed
- Registration URL: {REG_URL}
- Login URL / API endpoint: {observed from registration/login flow}
- Auth mechanism: form / OAuth / wallet / hybrid
- Token type: JWT (HS256) / opaque session cookie
- Token rotation: every request / on expiry / fixed
- Refresh endpoint: POST {url}
- Cross-subdomain cookies: {from auth-a.json, names only}

## Walk coverage
- Pre-walk URLs visited: {prewalk_n}
- Profile walked: A (p{PROFILE_A}). B untouched; auth state saved for Phase 2.
- Authenticated route ledger: raw/auth-route-coverage.jsonl ({navigated, redirected, error, not visited at cap})
- Route sources: standard SPA, visible menu, route manifest/static JS, operation candidates, resource graph, mitm
| Source | Count |
|---|---|
| Phase 0 unauth shape | {unauth_n} |
| Authwalk | {authwalk_n} |
| Merged (canonical) | {merged_n} |
| Auth-only (diff) | {auth_only_n} |
| Auth-only JS chunks | {new_js_n} |
| Auth-only source maps | {new_maps_n} |

## Top auth-only endpoints (Tier 1 for Phase 2)
- {METHOD URL}; likely {GET-list / POST-create / PATCH-update}

## Resource graph
- A-owned object types: {list with IDs and ownership evidence paths}
- B-owned equivalents: {list with IDs and ownership evidence paths}
- Missing child state: {exact prerequisite; relevant Phase 2 rows PARTIAL}
- Canonical files: raw/resource-graph.json, raw/resource-graph-b.json

## Registration diagnostics
| Account | Pass | Profile | Egress | Outcome | Released | Failure signature |
|---|---|---|---|---|---|---|
| A | 1 | pN | us-ws | {result} | {yes/no + reason} | {exact} |
| B | 1 | pN | us-ws | {result} | {yes/no + reason} | {from registrar verdict} |
- Likely failure class: profile-ip | proxy-provider | geo | deterministic | none
- Working configuration: {geo, egress, anti-bot setting}

## Blockers
- Captcha: {provider}, solved via manual / approved solver / not solved
- Phone verification: {not required / number used / all rejected + reason}
- KYC: {not encountered / REQUIRED}
- Paid plan: {not required / REQUIRED for provisioning}

## Anomalies observed (flagged, not pursued)
{Merged verdict anomalies; per hypothesis: local technique-ref or
historical-example citation, retrieval status, first untested Phase 2 angle.
Never credentials, token values, private object IDs, or response bodies.}

## Files generated
- raw/auth-a.json, raw/auth-b.json
- raw/prewalk-urls.txt, raw/prewalk-logs/prewalk-a.log
- raw/route-manifest-candidates.txt, raw/auth-route-coverage.jsonl
- raw/recon-endpoints-authwalk-a.txt, raw/recon-endpoints-authwalk-status.txt
- raw/recon-endpoints-merged.txt (canonical input for Phase 2)
- raw/recon-endpoints-auth-only.txt, raw/recon-shapes-merged.txt, raw/tier1-hosts.txt
- raw/js-urls-authwalk.txt, raw/js/authwalk-{hash}.js[.map], raw/source-maps-authwalk.txt
- raw/options-probe-urls.txt, raw/walk-counts.json
- raw/operation-candidates.jsonl (Phase 0 union plus authenticated candidates)
- raw/resource-graph.json, raw/resource-graph-b.json
- raw/phase01-helper-sha256.txt (exact canonical helper revisions used)
- hunt/account-creation-process.md
```

UNAUTH still writes the contract and produces the canonical Phase 2 inputs,
then stamps and validates the resource graph and refreshes the threat model:

```bash
if [ "$ACCESS_MODE" = "UNAUTH" ]; then
  cp $YOUR_TARGET_ROOT/raw/recon-endpoints.txt \
     $YOUR_TARGET_ROOT/raw/recon-endpoints-merged.txt 2>/dev/null
  : > $YOUR_TARGET_ROOT/raw/recon-endpoints-auth-only.txt
  awk '$NF ~ /^https?:\/\// {print $NF}' $YOUR_TARGET_ROOT/raw/recon-endpoints-merged.txt \
    | awk -F/ '{print $1"//"$3}' | sort -u | head -20 \
    > $YOUR_TARGET_ROOT/raw/tier1-hosts.txt 2>/dev/null
fi
[ -s "$YOUR_TARGET_ROOT/raw/resource-graph.json" ] \
  || { echo "ERROR: missing canonical resource graph"; exit 1; }
RESOURCE_GRAPH_TMP=$(mktemp "$YOUR_TARGET_ROOT/raw/resource-graph.json.XXXXXX")
jq --arg mode "$ACCESS_MODE" '.schema_version=1 | .access_mode=$mode' \
  "$YOUR_TARGET_ROOT/raw/resource-graph.json" > "$RESOURCE_GRAPH_TMP" \
  && mv "$RESOURCE_GRAPH_TMP" "$YOUR_TARGET_ROOT/raw/resource-graph.json"
python3 "$RESOURCE_GRAPH_VALIDATOR" "$YOUR_TARGET_ROOT" || exit 1
python3 "$THREAT_MODEL_HELPER" "$YOUR_TARGET_ROOT" derive \
  --target-name '{{target_norm}}' --scope '{{scope}}' \
  --access-mode "$ACCESS_MODE" --phase phase-01-access
python3 "$THREAT_MODEL_HELPER" "$YOUR_TARGET_ROOT" validate || exit 1
```

Before Phase 2 handoff, read `raw/threat-model.json`. Derive again with
`--identity '<A or B: actual role and tenant relation>'` per usable account,
or omit identities when none exists. Append each established role/ownership
boundary with `threat-model.py amend --change '{"text":"<concrete boundary
correction>","evidence":["raw/<evidence>"]}'`. Correct Phase 0 inferences that
changed. Keep credentials, tokens, and cookies in the Secure Vault.
