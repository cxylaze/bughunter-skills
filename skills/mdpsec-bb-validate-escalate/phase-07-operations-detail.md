# Phase 07 detail: accounts, profiles, knowledge base, PoC hosting, spin-offs

Open this file before acquiring browser profiles, consulting the knowledge
base, hosting a remote PoC, or triaging a spin-off lead. The local safety
override in `SKILL.md` wins over this legacy reference: researcher-owned
dummy accounts only; no passwords, cookies, tokens, API keys, or recovery
material stored or pasted in `sensitive/`, prompts, or reports (Secure Vault or
manual takeover instead); no CAPTCHA-solver, proxy, SMS, or social-identity
automation; no signup, install, transaction, or submission without explicit
related approval; when agent plenger2 and kal join, kal approval is required
for a new target and for installs on kal's side.

## Knowledge base (consult before escalating)

- `$YOUR_REFERENCE_ROOT/hunt-examples-INDEX.md` points to per-surface historical
  reports, including rejected claims. Check Status and triage activity before
  reusing a pattern. The finding's bug class is known here, so use the current
  per-surface table of contents to find its category anchor rather than reading
  the whole file. Counts in anchors change when reports are added. Historical
  examples are calibration, not proof, and never counterevidence.
- `$YOUR_REFERENCE_ROOT/ref-*-techniques.md` are per-class technique catalogues
  (auth, access-control, ssrf, graphql, injection, business-logic, file-upload,
  infrastructure, smartcontract, mobile, exposed-secrets, etc.). Load the ones
  matching the finding's bug class for concrete escalation patterns. For
  browser-dependent findings also load
  `$YOUR_REFERENCE_ROOT/ref-browser-state-techniques.md`.
- `$YOUR_TARGET_ROOT/raw/endpoints.json` is the catalog of every endpoint found
  in earlier phases, with auth state, methods allowed, and per-class test
  verdicts (IDOR, injection, mass-assign, etc.). Query it with
  `$YOUR_HELPERS_ROOT/bin/endpoints`: `get '<shape>'` for one endpoint's full
  history, `list --untested` for gaps, `pending --test <class>` for unexplored
  angles on the same shape. Run the CLI from `$YOUR_WORKSPACE_ROOT`, or pass
  `--target $YOUR_TARGET_ROOT/`. Get the finding's shape before escalating;
  prior verdicts on it, or on sibling shapes on the same host, often surface a
  ready-made chain. Append new test verdicts from validation with
  `endpoints append --json '...'`.
- `$YOUR_HELPERS_ROOT/coverage-angles.md` holds cross-phase coverage. Give each
  finding worker the related ledger attempts and ask it to record every new
  validation or escalation angle plus the refs actually used, including
  unresolved proof gaps. An earlier model's negative result is a lead to
  inspect, not a ban on stronger or materially different testing.

## Accounts and profiles

Account inventory lives with the target's non-secret account records (labels,
roles, account, member, and project IDs, login URL, assigned profile). Secrets
do not: log in through Secure Vault or manual takeover. Enumerate every
currently usable account before scheduling; earlier critical phases may have
created Accounts C and D in addition to A and B. Schedule around account state,
not a fixed A/B assumption, because accounts are scarcer than browser profiles.

- An account is not tied to a fixed profile. Load any documented usable account
  into any acquired profile. A pre-authenticated profile is a convenience; use
  fresh finding-owned profiles when needed.
- The same account can be logged in on multiple profiles at once. Other workers
  logged into the same account concurrently is fine, each on its own profile.
  Never hijack a profile another worker is actively using; acquire your own.
- IDOR and cross-tenant findings need two suitable accounts at once: the worker
  loads its assigned attacker and victim accounts together, on two profiles or
  via two separately authenticated sessions. A/B is the default pair; use C/D or
  another documented pair when tenant, role, or mutation isolation makes it
  better. This is allowed even if other workers use those accounts read-only on
  their own profiles.
- Unauthenticated findings need no account and must not touch documented
  authenticated accounts or their warmed profiles; use a fresh acquired profile
  or curl.
- The one hard exclusivity: two workers must never mutate the same account's
  state concurrently. Read-only, validation, and IDOR work can share accounts
  across profiles freely; account-mutating work cannot. A finding that mutates
  account-level config (session lifetime, MFA, entitlements, SAML) records the
  original value, restores it after proving, and runs on an account no other
  concurrent finding is mutating. If there are more concurrent mutating findings
  than suitable accounts, serialize the overflow.
- If a session expires, re-login through the vault or manual takeover. If
  logging an account into a second profile invalidates its other session
  (single-session enforcement), serialize that account's findings instead of
  running them in parallel.

### Acquiring profiles

First set `FIND_DIR` to the exact assigned finding folder, then
`FINDING_NAME=$(basename "$FIND_DIR")` and
`LEASE_PREFIX="${YOUR_LEASE_OWNER_PREFIX}:${YOUR_LEASE_CYCLE}:${FINDING_NAME}:"`.
Every profile this worker acquires uses a distinct owner below this prefix, such
as `${LEASE_PREFIX}browser-a`, `${LEASE_PREFIX}browser-b`,
`${LEASE_PREFIX}browser-c`, or `${LEASE_PREFIX}unauth`. Never acquire with a
target-only owner. Note the owner and CDP and mitm ports for each profile used.

- **Unauthenticated, curl, SSRF, or OOB shape:** no account. Use curl, or acquire
  through
  `python3 "$YOUR_HELPERS_ROOT/browser-lease.py" acquire --owner "${LEASE_PREFIX}unauth" --role escalate-unauth --origins-file "$YOUR_TARGET_ROOT/raw/scope-hosts.txt"`,
  then derive CDP as `$YOUR_CDP_BASE_PORT+N` and the capture proxy as
  `$YOUR_MITM_BASE_PORT+N`. Release through the same helper. Do not touch another
  worker's profile.
- **Authenticated browser shape:** use the documented account the orchestrator
  assigned; IDOR work uses its assigned attacker and victim pair. Acquire a
  clean profile per account through `$YOUR_HELPERS_ROOT/browser-lease.py` with a
  distinct finding-owned role, then log in through Secure Vault or manual
  takeover. Never hijack an in-use or warmed profile.
- **Authenticated curl shape:** use the assigned account's authenticated session
  obtained through the approved flow; use both assigned accounts for IDOR. No
  profile is needed. Do not write session material to files or prompts.

### More accounts, or a dead account

An additional dummy account may be created only with explicit related approval;
there is no CAPTCHA-solver or signup automation under the local override, so a
captcha is a manual-takeover step. Create one when an account is locked,
restricted, or reset out from under the worker, or when the finding genuinely
needs more accounts than the usable documented inventory (multi-tenant chains,
role matrices). The orchestrator reserves a unique unused account label before
dispatching registration work so concurrent workers cannot choose the same
label. After creating one, immediately record its non-secret details (label,
email or username if the user approves recording it, login URL, account,
member, and project IDs, the profile it lives on) in the account inventory,
never overwriting an existing account, and keep the password in Secure Vault
only. Flag BLOCKED on an account issue only if registration itself is
impossible: payment, phone, or KYC wall, or a captcha that cannot be passed
manually. Never overwrite or rewrite existing inventory entries.

### Releasing profiles

Release every profile used, including pre-authenticated ones, with
`browser-profile-command release N --if-owner "$RECORDED_OWNER"`, then run
`browser-profile-command release-prefix "$LEASE_PREFIX"` as this finding's
safety sweep. Never release a pre-existing active profile owned by another
worker; acquire that profile under this finding's owner first or use a fresh
slot. Leave no matching lease held when finished.

## Flow issue log

Keep operational snags in the private cycle log
`$YOUR_WORKSPACE_ROOT/FLOW-ISSUES.md`. Log capture failures, tool defects,
prompt gaps, account-state surprises, flaky infrastructure, and manual
workarounds immediately:

```bash
$YOUR_HELPERS_ROOT/bin/flow-issue.py \
  --phase phase-07-validate-escalate --finding "$FINDING_NAME" \
  --symptom '<what failed>' --cause '<known cause or UNKNOWN>' \
  --workaround '<exact safe workaround>' \
  --evidence-impact '<NONE or exact limitation>' \
  --permanent-fix '<suggested next-run fix>' --status WORKED-AROUND
```

Workers return any snag to the orchestrator, which confirms the entry exists.
Do not log ordinary negative security tests, report claims, or secrets. The log
is operational review material and must never be copied into a public report
package.

## Phase tracking

When a runner exists, run the start command first and the finish command at
the end. Start records the phase start time for the runner timer and does not
auto-advance to any next phase. Skip both when no runner exists. Phase 7 sends
no notifications; blocked findings are recorded in their files and the session
summary while other findings continue.

```bash
$YOUR_HUNT_BIN/hunt-phase-event start '{{platform}}' '{{handle}}' '{{target_norm}}' phase-07-validate-escalate false
$YOUR_HUNT_BIN/hunt-phase-event finish '{{platform}}' '{{handle}}' '{{target_norm}}' phase-07-validate-escalate false
```

The existing backend flow fans validated reports into P08 without a P07
notification.

## Remote PoC hosting

- **Register every remote PoC.** Use the managed PoC endpoint documented in
  `$YOUR_HELPERS_ROOT/your-poc-runtime.md` for every VPS service. P07 deployments
  start `temporary`, expire after 24 hours unless renewed or promoted, and
  belong to the exact finding. Never use `nohup`, an untracked process or
  service, or a production mail server for new PoCs. Hosting anything externally
  needs explicit related approval under the local override.
- **Keep required PoC infra alive; tear down throwaway artifacts.** Anything the
  final v2 PoC depends on stays up through P08 and P09 and is declared in the
  private `archive/POC-RUNTIME.json`. Attach source, document redeploy, and
  expose a host override. Save the server file in v2 and reference it inline.
  Retire intermediate deployments immediately. DISPROVEN retires all finding
  PoCs. BLOCKED suspends the public runtime but retains source and the
  deployment record. Leave no untracked listener.
- **Make DNS rebinding proof portable.** Prefer `your-rebinding-service` when
  its two-address, TTL-zero behavior reliably proves the sink. Report both
  encoded IPs, the exact hostname, bounded retries, the expected success
  signal, and cleanup. Every submit-ready rebinding report attaches a
  deterministic DNS server fallback with a triage-owned `REBIND_BASE` override
  unless another self-contained deterministic path exists. Do not force
  `your-rebinding-service` when caching, blocking, IPv6, CNAME, answer-order, or
  timing requirements make it unsuitable. Public `your-rebinding-service` plus
  a triage-run fallback means `POC-RUNTIME.json` uses `required:false`; stop
  every research-time DNS listener after evidence capture. If the managed
  runtime lacks UDP DNS, a final proof requiring researcher-operated live DNS is
  BLOCKED for P09 rather than left running manually.

## Spin-off lead triage

When a worker hands back a spin-off lead, triage it; never drop it. The default
is to pursue worthwhile leads, not shelve them, within scope, account
scheduling, and explicit-approval limits.

1. **Filter.** Drop it only if it is out of scope or a duplicate of an existing
   finding or report. Say which, briefly, and move on.
2. **Pressure-test the severity, then promote and dispatch.** Do not take the
   finder's severity label at face value; a worker's "medium" guess is often
   optimistic. Challenge it with a "so what?": what concretely does an attacker
   gain, is there real evidence it actually works (a confirmed response, not a
   suggestive error string or a theoretical path), and does that impact
   genuinely reach medium or above?
   **SSRF kill rule (do not reframe and keep).** When an SSRF lead's escalation
   disproves internal reach and there is no internal-response read, status,
   timing, or size oracle, protocol smuggling, file read, or concrete
   privileged server-side request, the finding is NA, External-only under
   researcher submission policy regardless of self-assigned severity. Flip it to
   DISPROVED and stop; do not keep it as Medium or spend more cycles
   characterizing the primitive. Trusted egress IP, leaked trace headers,
   attacker-controlled outbound OAuth credentials, full read of a public
   external host, external-only header injection, and hypothetical future
   routing do not rescue it. See `ref-ssrf-techniques.md`, section "When to DROP
   an SSRF". A completed internal connection or oracle may remain a P07 lead for
   escalation, but it is not sufficient impact on its own. P09 submits SSRF only
   when final evidence supports High or Critical.
3. **File resource-gated leads.** If a lead is plausibly medium or above but
   needs something not available (a valid API key, a second VPS, an account type
   that cannot be created even with approval), append it to
   `$YOUR_DIG_ROOT/SPINOFF-LEADS.md` with the exact required resource so the
   researcher or a later run can resume it. Send no notification.
4. **File only, low value.** Leads clearly below medium (low or informational
   with no escalation path) go to `$YOUR_DIG_ROOT/SPINOFF-LEADS.md` with what,
   where, why, evidence, and the finding they came from, for the researcher to
   skim.
5. **Recursion bound.** A lead surfaced by a worker that was itself spawned from
   a spin-off lead is always just filed, with no further auto-dispatch, to keep
   the run from ballooning. Only first-generation leads from the original dig
   findings get auto-dispatched.
