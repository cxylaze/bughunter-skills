# Phase 1 detail: supplied credentials, identities, and fallback ladders

Open this only when account creation is explicitly approved and the main
[phase-01-access.md](phase-01-access.md) reaches supplied credentials, identity
selection, or a failed native signup. The safety override in the main file and
[../SKILL.md](../SKILL.md) governs every rung below. A rung not approved or
not available is recorded unavailable — never silently run, never reported
tested-negative.

## Supplied platform credentials

Read the status file's `instruction` and each asset's `inquiry_description`
in full before classifying a signup rejection: a researcher-email-domain grant
is stated only there, and that text alone satisfies the "target explicitly
requires the matching platform researcher domain" condition below. Never echo
secret values or copy them out of the supplied file into chat, prompt files,
`raw/`, logs, or reports; validated credentials go to the Secure Vault/manual
takeover, and files record only label/role, login URL, and secret location.

- Privately read each `credentials.claimed[]` value, map its labelled account
  or role to the target login, and test supplied accounts **before** creating
  A or B. A supplied account counts only after a live authenticated view
  proves it works. Use validated accounts as A, B, C, or D as appropriate.
- Email address with no password: do not try a shared research password. Use
  the target's normal **Forgot password** flow with that email, once. Record
  the request timestamp before submitting. For a supplied Bugcrowd/HackerOne
  researcher-domain address, query the forwarded destination
  `$YOUR_FORWARDED_INBOX` and isolate only the matching reset message by
  subject and timestamp. Set a fresh run-specific password, validate the real
  authenticated view, and save it in the Secure Vault. No reset route, no
  matching message, or a blocked reset marks that identity unusable; continue
  native signup if approved.
- Passwordless target: when the supplied value is an email/username and the
  target logs in by magic link, email code, or social sign-in, that route
  **is** the credential. Request the link/code for that exact identity on the
  normal login page, read it at the forwarded destination, complete sign-in.
  Do not treat a missing password as unusable and do not look for a Forgot
  Password route that does not exist. One identity per tenant means driving
  each through the same route to get A and B, not registering natively.
- `request_pending`, `request_required`, `claimed_no_values`, or
  `unavailable`: do not ask the user whether to continue. Continue the
  approved native ladder and finish PARTIAL or UNAUTH if no usable access is
  found. Create fresh accounts only for missing independent identities or when
  every supplied credential is proven unusable. Record failed supplied logins
  and exact blockers without secret values.
- Supplied identities are exempt from the generated-identity alias rules
  below. Use them exactly as issued, including a bare
  `<PLATFORM_ALIAS_BASE>@<HACKERONE_ALIAS_DOMAIN>` with no plus suffix and
  reuse across A/B when the program issued one identity per tenant. Never
  regenerate, substitute, add a plus suffix, or reject one for failing the
  freshness rule.

### Pending requested aliases: check mail before native signup

For every `request_pending` asset with `requested_aliases`, check forwarded
mail first. HackerOne/Bugcrowd researcher-domain aliases forward to
`$YOUR_FORWARDED_INBOX`. Query only that destination; filter in-process for an
exact requested alias, program handle, asset identifier, expected subject, and
mail newer than `request_submitted_at`. Never print or retain unrelated
messages.

Some programs ignore the typed aliases and provision a different plus alias.
Accept a non-exact match only when authenticated sender or forwarding headers
identify the program, the timestamp is newer than `request_submitted_at`, and
the content is account activation, password setup, or reset for the expected
asset. Record the actual recipient alias as the identity. A timestamp alone is
never enough.

Search the active rolling store at `/emails` first; on a miss search the
historical store at `/archive/emails` with the same authenticated `to`,
subject, and limit filters. The active store holds only the newest 500
messages globally, so an active miss is not evidence the program never sent
mail. Archive results are newest-last, like the active endpoint. Do not
broaden either query beyond the exact forwarded destination and run-owned
identity markers.

An activation link, temporary password, password-setup link, or reset message
is supplied access: drive it in the target browser, validate the authenticated
view, and save the resulting credential in the Secure Vault.

If an archived link/temporary password expired or neither store has matching
provisioning mail, try Forgot Password once for each exact requested alias
when the target exposes a reset route. Record the request time, then check the
active store for only the matching newer reset message. A successful reset
proves the program provisioned the account even if the original message aged
out. Unknown-account response, no matching reset mail, or no reset route
exhausts that alias without intervention. Check this sequence once at Phase 1
start; do not wait or ask. Continue the approved native ladder, then PARTIAL
or UNAUTH. A later platform sync may still turn the pending request into
claimed values for a future run.

## Blind-run identity rule

Create new unique identities for native signup. Never log in with an account
found outside the run-local ledger, except frozen run-local supplied
credentials, the configured social fallback after native failures, and the
final matching platform-alias fallback. The social exception uses dedicated
researcher-owned identities and may create a new target account or reopen a
prior target-side account linked to that identity. The platform-alias
exception always creates a fresh unique plus alias for this run and account.
Record `target_account_state=new|existing|unknown`; never claim an existing
social account was freshly registered. Validate every usable identity live.
Never read canonical or prior-run target credentials.

## Picking identities (Step 3)

- **Names**: realistic first + last matching the target's locale. TLD is the
  primary signal (`.fi` Finnish, `.de` German, `.uk` British;
  `.com`/`.io`/`.net` default to US/UK English unless recon says otherwise).
  A and B differ. Never "Test", "BugBounty", "Admin", "asdf".
- **Email**: configured catch-all domains in order `<CATCH_ALL_DOMAIN_1>`,
  `<CATCH_ALL_DOMAIN_2>`, `<CATCH_ALL_DOMAIN_3>`, `<CATCH_ALL_DOMAIN_4>`.
  Move to the next only after a deterministic domain rejection.
- **Phone**: researcher-owned test number permitted by target and program
  rules; A and B distinct when the workflow requires it; never a real
  person's number.
- **DOB**: pre-1990; A and B may share.
- **Password**: researcher-chosen test password stored outside the prompt
  (Secure Vault). If the target rejects it under a concrete policy, make the
  smallest compliant change and record the actual password in the vault. A
  password-policy rejection is not a domain, captcha, profile, or egress
  failure.

```bash
TS=$(date +%s)
# PASSWORD comes from the Secure Vault / manual entry; never hardcode it here.
A_FIRST="..."; A_LAST="..."; PHONE_A="..."
B_FIRST="..."; B_LAST="..."; PHONE_B="..."
DOB="..."   # pre-1990, e.g. 1984-03-19
slug() { echo "$1.$2" | iconv -t ASCII//TRANSLIT 2>/dev/null | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z.' ; }
ACCOUNT_EMAIL_POLICY="catchall"  # final fallback may become platform-alias
CATCHALL_DOMAIN="<CATCH_ALL_DOMAIN_1>"  # retry order 1, 2, 3, 4
case "$CATCHALL_DOMAIN" in
  <CATCH_ALL_DOMAIN_1>|<CATCH_ALL_DOMAIN_2>|<CATCH_ALL_DOMAIN_3>|<CATCH_ALL_DOMAIN_4>) ;;
  *) echo "ERROR: invalid catch-all domain"; exit 1 ;;
esac
ACCT_A_EMAIL="$(slug "$A_FIRST" "$A_LAST").${TS}@${CATCHALL_DOMAIN}"
ACCT_B_EMAIL="$(slug "$B_FIRST" "$B_LAST").${TS}@${CATCHALL_DOMAIN}"
MAILBOX_QUERY_A="$ACCT_A_EMAIL"; MAILBOX_QUERY_B="$ACCT_B_EMAIL"
```

Record `ACCOUNT_EMAIL_POLICY`, `CATCHALL_DOMAIN`, any platform alias used, and
every domain rejection in `hunt/account-creation-process.md`. Before requesting
each verification message, record the UTC send time. Query only the exact
catch-all address for catch-all identities. For a platform alias, query
`$YOUR_FORWARDED_INBOX` and isolate by expected subject and request timestamp.
Email verification for catch-all accounts: poll
`https://<EMAIL_API_HOST>/emails?to=<exact-address>`; pull the link or OTP
only from the matching message.

The email ladder is bounded and separate from the profile/egress ladder. On an
exact `email domain not allowed`, `invalid email`, or equivalent rejection
before account creation, try domains 1→2→3→4 in the same profile. Email-domain
validation is not an egress retry: replace only the address in the same
controlled pass; do not acquire a new profile merely to change an invalid
domain. After all configured domains fail, continue through applicable social
identities, then one final matching platform-alias retry. Captcha, generic
403, timeout, fraud rejection, or `security_not_allowed` is not proof an
email domain failed; those remain profile/egress diagnostics.

## Identity fallback order (fixed)

1. Configured catch-all domains on native signup.
2. Distinct researcher-owned social identities, only when the target visibly
   offers that sign-in method, only after native signup is exhausted.
3. One unique matching platform alias through native signup:
   `<PLATFORM_ALIAS_BASE>+<unique>@<HACKERONE_ALIAS_DOMAIN>` for HackerOne or
   `<PLATFORM_ALIAS_BASE>+<unique>@<BUGCROWD_ALIAS_DOMAIN>` for Bugcrowd.
   Other platforms have no configured alias fallback. Never use one platform's
   alias on another, never the bare alias, never reuse an alias, never use it
   before catch-alls and applicable social identities are exhausted. This
   Phase 1 final fallback is an explicit exception to the general reservation
   of platform aliases for post-finding validation. Social profiles may be
   CDP-only and may not provide traffic-capture files.

Shortcut limits: never repeat unchanged submissions against a deterministic
wall; try social only if changing route could plausibly bypass it. A post-auth
KYC/payment/invite/residency/entitlement wall proven identical after social
login is exhausted — do not burn remaining identities or an alias on it. **That
shortcut never skips the alias fallback for a pre-auth identity rejection**
(email-domain constraint, tenant/org allowlist); that is what the alias exists
for. When the status file names a required researcher domain, go straight to
the matching alias instead of spending catch-all/social rungs on a domain
known to fail. Mode-from-evidence rules: main file, ACCESS MODE.

## Five-profile native ladder (legacy, approval-gated)

Run only where the user explicitly approved proxy/profile automation and
the program allows it. Otherwise one approved native attempt (or manual
takeover) plus recorded blockers is the whole ladder. Desktop Chrome only;
never register or log in on a phone — phones are SMS inboxes only.

Record a diagnostics row before each pass:

| Account | Pass | Profile | Egress mode and country | Outcome | Released | Failure signature |
|---------|------|---------|-------------------------|---------|----------|-------------------|
| A | 1/2/3/4/5 or social | pN | `us-ws`, `gb-sticky`, `google-native-tls` | success/fail | yes/no + reason | exact page error, HTTP status, captcha vendor, or timeout |

- Five distinct flow-capable desktop profiles before identity fallback, per
  required account; one controlled native-signup pass each; one pass per
  profile; never repeat the same submission on the same profile with unchanged
  conditions. Do not ask the user after the first four recoverable failures.
  After those passes, exhaust applicable social identities, then allow one
  final matching platform-alias native retry at the most promising proven
  native condition. That retry changes identity, not the five-pass egress
  diagnosis, and does not restart the ladder.
- Passes must vary useful conditions: fresh static `<YOUR_PROXY_PROVIDER>` IPs
  in the expected geo, an alternate geo when not country-locked, and a fresh
  same-country sticky provider path when available. B starts with A's proven
  working geo/provider, not a guessed default. Never rotating mode for signup;
  IP rotation breaks sessions. Run the browser manager's `country N` check
  before navigation to capture live egress; verify live country and IP.
  Retry proxy validation once; a dead proxy validation does not consume a
  signup pass — acquire another condition.
- **Pass 1:** the initially acquired profile, expected geo. Multi-step pages
  and email verification are part of this single pass.
- **Before every replacement:** poll email and try login to determine whether
  the previous pass actually created the account. Save diagnostics. Confirmed
  unauthenticated → release immediately
  (`browser-lease.py release --profile N --owner OWNER --role access-a-failed-pass-N`).
  Authenticated or uncertain → keep held and reconcile before another
  submission. Never release a profile holding authenticated/uncertain state.
- **Pass 2:** fresh profile, same geo/provider — separates one exit-IP failure
  from a geo/provider failure.
- **Pass 3:** fresh profile, different supported geo (prefer `us` if 1–2 were
  not US, `gb` if they were). Warm-browse the target origin first.
- **Pass 4:** change provider — country-locked: fresh profile with validated
  sticky exit in the expected country; otherwise another untried geo.
- **Pass 5:** most promising condition so far with a fresh exit IP; if none
  progressed further, an untried geo or same-country provider. Do not
  duplicate Pass 4's geo/provider/exit without recording that alternatives
  failed validation or were unavailable.
- Classify conservatively: one profile fails, later same-geo succeeds →
  profile/exit-IP block. Both primary-provider passes fail, same-geo alternate
  succeeds → provider block. Two same-geo fail, alternate-geo succeeds →
  original geo/provider reputation, not an application blocker. All five fail
  with the same deterministic validation response → application or identity
  requirement; continue to social (if offered), then matching platform alias,
  before using that classification at mode selection.

Track the winning lease explicitly and rebind before writing the recipe,
provisioning, or dispatching the walker — never dispatch the walker with the
original failed profile:

```bash
WINNING_PROFILE_A="$PROFILE_A"; WINNING_OWNER_A="$OWNER_A"
WINNING_GEO_A="${GEO:-${EXPECTED_CC:-}}"; WINNING_PROVIDER_A=<YOUR_PROXY_PROVIDER>
WINNING_CAPTURE_MODE_A=mitm; AUTH_METHOD_A=native
# On a Pass 2-5 / social / alias win, set WINNING_* to the literal winner, then:
if [ "$WINNING_PROFILE_A" != "$PROFILE_A" ]; then
  PROFILE_A="$WINNING_PROFILE_A"; OWNER_A="$WINNING_OWNER_A"
  CDP_A=$((YOUR_CDP_BASE_PORT + PROFILE_A)); MITM_A=$((YOUR_MITM_BASE_PORT + PROFILE_A))
fi
```

Retry-profile acquisition (Pass 2; same shape for 3–5 and B with label `b`):
one unavailable retry is recorded; remaining conditions continue.

```bash
ACCOUNT_LABEL=a; PASS_N=2
RETRY_OWNER="${YOUR_LEASE_OWNER_PREFIX}:${YOUR_LEASE_CYCLE}:profile-${ACCOUNT_LABEL}-retry-${PASS_N}"
ACQ_RETRY=$(python3 "$YOUR_HELPERS_ROOT/browser-lease.py" acquire \
  --owner "$RETRY_OWNER" --role "access-${ACCOUNT_LABEL}-retry" --geo "${GEO:-}" \
  --origins-file "$SCOPE_HOSTS_FILE")
PROFILE_RETRY=$(echo "$ACQ_RETRY" | grep -oE '^[0-9]+' | head -1)
if [ -z "$PROFILE_RETRY" ]; then
  echo "WARN: pass $PASS_N unavailable; continue remaining conditions"
else
  CDP_RETRY=$((YOUR_CDP_BASE_PORT + PROFILE_RETRY)); MITM_RETRY=$((YOUR_MITM_BASE_PORT + PROFILE_RETRY))
  if [ -n "${EXPECTED_CC:-}" ] && [ -z "${GEO:-}" ]; then
    sudo -u "$YOUR_BROWSER_USER" $YOUR_BROWSER_PROFILE_COMMAND country "$PROFILE_RETRY" "$EXPECTED_CC"
  fi
  sudo -u "$YOUR_BROWSER_USER" $YOUR_BROWSER_PROFILE_COMMAND country "$PROFILE_RETRY"
fi
```

## Social fallback (after native, approval-gated)

Only when a visible supported social sign-in control exists. Try configured
researcher-owned identities in order, skipping any already attempted for this
target; each identity serves at most one target account and one pass; never
reuse A's identity for B. Keep addresses/recovery material outside the prompt.
Provider recovery: fresh challenge timestamp, configured recovery destination
or SMS inbox, query only the matching newer challenge.

```bash
SOCIAL_OWNER="${YOUR_LEASE_OWNER_PREFIX}:${YOUR_LEASE_CYCLE}:profile-a-social-${SOCIAL_N}"
SOCIAL_ACQ=$(python3 "$YOUR_HELPERS_ROOT/browser-lease.py" prepare-social \
  --profile "$SOCIAL_N" --owner "$SOCIAL_OWNER" --role access-a-google \
  --origins-file "$SCOPE_HOSTS_FILE")
```

`prepare-social` clears only target-origin cookies/storage/cache/tabs,
preserves provider cookies, verifies target cookies are empty. Drive the
target's real social button via CDP. Do not navigate provider account settings,
change recovery data, or test the provider. Success ends on a real
target-authenticated view with a target session credential. Classify
new/existing/unknown account state; existing researcher-owned state is usable
but recorded as such. On failure record the target error and release that
exact owner before the next identity. On success set
`WINNING_PROFILE_A=$SOCIAL_N`, `WINNING_OWNER_A=$SOCIAL_OWNER`,
`WINNING_GEO_A=<observed-geo>`, `WINNING_PROVIDER_A=<YOUR_PROXY_PROVIDER>-native-tls`,
`WINNING_CAPTURE_MODE_A=cdp-only-native-tls`, `AUTH_METHOD_A=social`; recompute
`PROFILE_A/OWNER_A/CDP_A/MITM_A`; keep the winner leased. The walk then uses
CDP route evidence, ignores any flow file, and cannot be RICH solely from this
capture.

## Platform-alias native fallback (after social)

Once per required account, only after all four catch-all domains were
deterministically rejected or the target explicitly requires the matching
platform researcher domain, and applicable social identities are unavailable
or exhausted. Do not use it to relabel a captcha, bot, IP, geo, KYC, payment,
invite, or generic fraud rejection as an email-domain failure.

```bash
case "{{platform}}" in
  hackerone) PLATFORM_ALIAS_DOMAIN="<HACKERONE_ALIAS_DOMAIN>" ;;
  bugcrowd)  PLATFORM_ALIAS_DOMAIN="<BUGCROWD_ALIAS_DOMAIN>" ;;
  *)         PLATFORM_ALIAS_DOMAIN="" ;;
esac
if [ -n "$PLATFORM_ALIAS_DOMAIN" ]; then
  ACCOUNT_EMAIL_POLICY="platform-alias"
  ACCT_A_EMAIL="<PLATFORM_ALIAS_BASE>+workflow-a-${TS}@${PLATFORM_ALIAS_DOMAIN}"
  MAILBOX_QUERY_A="$YOUR_FORWARDED_INBOX"
else
  echo "platform alias unavailable for {{platform}}"
fi
```

Fresh flow-capable profile at the most promising proven native condition; one
identity attempt, not a new ladder. Record UTC send time; query
`$YOUR_FORWARDED_INBOX` for only the matching newer subject/request. Failure:
save diagnostics, release that lease. Success: literal winning profile/owner,
`WINNING_CAPTURE_MODE_A=mitm`, `AUTH_METHOD_A=platform-alias`,
`target_account_state=new`; keep leased. B uses
`<PLATFORM_ALIAS_BASE>+workflow-b-${TS}@${PLATFORM_ALIAS_DOMAIN}` on its own
fresh profile; add a further unique suffix if any generated alias was already
attempted.

If all approved native passes, social identities, and the matching alias fail
or are unavailable for A: do not dispatch subagents; record the exact failure
and derive UNAUTH/PARTIAL without asking. No supported social
button → record `social fallback unavailable`. Platform neither HackerOne nor
Bugcrowd → record `platform alias unavailable`; never borrow another
platform's domain. Only an unresolved actionable CAPTCHA/anti-bot challenge in
a held profile goes to user intervention (see main file).
