# Phase 1 detail: browser profiles, CAPTCHA/anti-bot, SMS, MFA

Open this when acquiring profiles, driving registration, or hitting a
challenge, SMS gate, or MFA enrollment. The local safety override in
[../SKILL.md](../SKILL.md) wins: no CAPTCHA-solver, proxy, SMS, or
social-identity automation and no signup without explicit related approval;
never store passwords, cookies, tokens, API keys, TOTP seeds, or recovery
codes in `sensitive/`, prompt files, `raw/`, logs, screenshots, or reports —
Secure Vault or manual takeover only. Default challenge handling is manual
handoff or a recorded blocker, not a solver.

## Acquiring Account A's first profile (Step 2)

Never hardcode a native-signup profile number. Pass a geo supported by the
browser manager when the target is region-specific, or `acquire` with no geo
when region does not matter. Keep reserved social identities in the browser
manager's own configuration, not in prompts. Acquire only A now; do not reserve
B before A proves a working configuration. B is acquired after A succeeds and
starts on A's exact working geo/provider. A and B are not each other's
fallbacks: if A fails, acquire a new profile for A; no B lease exists yet.

```bash
# EXPECTED_CC="us"  # target's expected 2-letter country from recon/locale
# GEO="us"          # EXPECTED_CC for us/gb/au/de/sg; otherwise empty + proxy country below
OWNER_A="${YOUR_LEASE_OWNER_PREFIX}:${YOUR_LEASE_CYCLE}:profile-a"
ACQ_A=$(python3 "$YOUR_HELPERS_ROOT/browser-lease.py" acquire \
  --owner "$OWNER_A" --role access-a --geo "${GEO:-}" --origins-file "$SCOPE_HOSTS_FILE")
PROFILE_A=$(echo "$ACQ_A" | grep -oE '^[0-9]+' | head -1)
[ -z "$PROFILE_A" ] && { echo "ERROR: failed to acquire profile A. Output: $ACQ_A"; exit 1; }
CDP_A=$((YOUR_CDP_BASE_PORT + PROFILE_A)); MITM_A=$((YOUR_MITM_BASE_PORT + PROFILE_A))
if [ -n "${EXPECTED_CC:-}" ] && [ -z "${GEO:-}" ]; then
  sudo -u "$YOUR_BROWSER_USER" $YOUR_BROWSER_PROFILE_COMMAND country "$PROFILE_A" "$EXPECTED_CC"
fi
sudo -u "$YOUR_BROWSER_USER" $YOUR_BROWSER_PROFILE_COMMAND list
echo "A=p$PROFILE_A CDP=$CDP_A mitm=$MITM_A"
sudo -u "$YOUR_BROWSER_USER" $YOUR_BROWSER_PROFILE_COMMAND country "$PROFILE_A"
```

If `acquire` returns "no free profile", STOP. Do not release another client's
profile. Surface contention. If the browser manager is unreachable in
pre-flight, surface and stop.

## Driving registration (Step 4 mechanics)

The orchestrator registers A itself; A is the reference run B replays.
`REG_URL` is the exact registration URL from Phase 0 Auth Surface. Seed
`raw/scope-hosts.txt` only when missing and the target is not a wildcard
(wildcard with no scope file is an error); default `REG_URL` to
`https://<seed-host>/` (first scope host for wildcard, else apex) only when
Phase 0 gave none. Before navigation, reconcile the registration host: a
first-party functional sibling documented by Phase 0 or directly reached from
the listed target's signup flow is added to `raw/functional-sibling-hosts.tsv`
(host, role, concrete redirect/link/form/API evidence) and
`raw/scope-hosts.txt` first. Never add a third-party IdP or payment host.

```bash
REG_URL=""  # exact Registration page URL from phase-00-recon.md Auth Surface
if [ ! -s "$SCOPE_HOSTS_FILE" ]; then
  case "$TARGET" in
    wild.*) echo "ERROR: wildcard target has no in-scope scope-hosts.txt"; exit 1 ;;
    *)      echo "$APEX" > "$SCOPE_HOSTS_FILE" ;;
  esac
fi
if [ -z "$REG_URL" ]; then
  case "$TARGET" in
    wild.*) DEFAULT_REG_HOST=$(head -1 "$SCOPE_HOSTS_FILE" 2>/dev/null) ;;
    *)      DEFAULT_REG_HOST="$APEX" ;;
  esac
  [ -n "$DEFAULT_REG_HOST" ] || { echo "ERROR: no registration seed host"; exit 1; }
  REG_URL="https://$DEFAULT_REG_HOST/"
fi
REG_HOST=$(printf '%s\n' "$REG_URL" | sed -E 's|^[A-Za-z][A-Za-z0-9+.-]*://||; s|/.*||; s|:[0-9]+$||' | tr '[:upper:]' '[:lower:]')
FUNCTIONAL_SIBLING_HOST=""  # REG_HOST only after the evidence review above
FUNCTIONAL_ROLE="auth/account"
FUNCTIONAL_EVIDENCE=""      # exact listed-target URL + redirect/link/form evidence
if [ -n "$FUNCTIONAL_SIBLING_HOST" ]; then
  [ "$FUNCTIONAL_SIBLING_HOST" = "$REG_HOST" ] || { echo "ERROR: sibling does not match registration host"; exit 1; }
  [ -n "$FUNCTIONAL_EVIDENCE" ] || { echo "ERROR: functional sibling evidence is required"; exit 1; }
  printf '%s\t%s\t%s\n' "$FUNCTIONAL_SIBLING_HOST" "$FUNCTIONAL_ROLE" "$FUNCTIONAL_EVIDENCE" \
    >> raw/functional-sibling-hosts.tsv
  { cat "$SCOPE_HOSTS_FILE"; printf '%s\n' "$FUNCTIONAL_SIBLING_HOST"; } \
    | sort -u > "$SCOPE_HOSTS_FILE.tmp"
  mv "$SCOPE_HOSTS_FILE.tmp" "$SCOPE_HOSTS_FILE"
fi
```

Open Chrome via CDP on `http://$YOUR_CDP_HOST:$CDP_A`, navigate, read the page,
do the next thing, repeat until authenticated. Tools: CDP (`/json/list`,
`Page.navigate`, `Runtime.evaluate`, `Network.getCookies`,
`Input.dispatchKeyEvent`); catch-all email at
`GET https://<EMAIL_API_HOST>/emails?to=<exact-account-address>` with
`X-Api-Key` from the protected secret store; traffic capture at
`$YOUR_BROWSER_FLOW_DIR/p$PROFILE_A/current.flow` when capture is approved.

Page mechanics: dismiss cookie/consent/region banners first; switch to English
if offered; match inputs generically (type, name, id, autocomplete,
placeholder, label), never hardcode per-site selectors; React inputs need the
prototype `value` setter plus dispatched `input`/`change` events
(`el.value = x` alone does not update React state); multi-step signup means
re-reading the page after each submit and filling the next form.

Done criteria are in the main file, Step 4. Registration done is not access
done: provisioning (Step 6) establishes whether anything is behind the login.

## CAPTCHA and anti-bot classification

Record the vendor, version, iframe host, visible challenge text, response-token
length, and whether the flow contains a solver recognition request. Custom
hCaptcha asset hosts may not match an extension's `*.hcaptcha.com/captcha/*`
content-script rule. Legacy GeeTest v3 (`.geetest_panel`) differs from GeeTest
v4 (`.geetest_captcha`); do not group them under a generic captcha failure. A
recognition request plus an empty target token means a solver acted but the
challenge was rejected. No recognition request with a custom iframe host
usually means an injection or unsupported-widget gap.

Legacy solver behaviour, only where explicitly approved and program-allowed:
`<YOUR_CAPTCHA_SOLVER>` attempts reCAPTCHA, hCaptcha, Turnstile, Cloudflare,
and GeeTest in-page; wait up to 30s and never click the widget during the
extension pass; a timeout means the extension pass failed, not that every API
path is unavailable. Supported token captchas get one bounded API fallback
after the extension pass — at most one token job per distinct
sitekey/profile condition, before rotating. The helper currently supports
hCaptcha:

```bash
python3 "$HELP/captcha-fallback.py" \
  --profile "$PROFILE_A" --provider hcaptcha --url-prefix "$REG_URL"
```

It reads the key from the managed extension, sends the exact profile proxy,
cookies, page URL, sitekey, and real browser User-Agent through the solver's
documented Token API, then injects through the widget's page callback. It
never prints the key, proxy credentials, or token. It rejects an active
alternate-provider override because the API would solve from a different IP
than Chrome. It does not submit the target form: submit normally and verify
the target response. `token-injected-target-unverified` is not success. A
provider timeout remains unresolved and proceeds to the next useful approved
condition. A target rejection (e.g. HTTP 422) remains a captcha failure and
must not be relabelled an email-domain rejection. Custom vendor endpoints can
reject an otherwise valid standard hCaptcha token. Legacy GeeTest v3: solver
v0.6.1 may detect the panel without moving the slider; there is a GeeTest
recognition API but no GeeTest Token API — do not claim API fallback success
unless a version-matched drag executor reaches the target's verified state.

Bot-wall signatures (apply any approved fix to the next fresh profile, never
by mutating the held one):

- **Kasada** (`KPSDK`/`ips.js` + `KP_UIDz` cookie; blank or stuck page):
  caused by stealth injector JS patches. Profiles default to webrtc-only,
  which passes. If the full set is on, `echo off > $YOUR_STEALTH_MODE` or
  remove `$YOUR_STEALTH_FEATURES` before the next acquire. MITM is irrelevant.
- **CDN bot protection** (`_abck=~-1~` + `403 Access Denied` on POST): MITM TLS
  fails the edge sensor; the flow needs MITM off. Stealth is irrelevant.
- **Fingerprint reject, form error, blank page, or two fill attempts with no
  progress:** next fresh approved profile, or record the blocker.

Never connect to VNC; it is a user-only escape hatch. Surface an unresolved
interactive CAPTCHA/anti-bot challenge only when it remains visible and
actionable in a held profile and the user solving that exact challenge could
plausibly change the outcome (intervention rules in the main file). Generic
403s, blank pages, and fingerprint rejection are documented and moved past —
the block is data. Follow program identification-header and rate-limit rules;
auth headers and explicit test-payload headers are the payload itself.

## SMS OTP (last resort, approval-gated)

Prefer email. Provider order, current number inventory, and inbox commands
live in `$YOUR_RESOURCE_GUIDE` § "SMS OTP (last resort)". Poll only messages
newer than send time; physical SIMs only after virtual options fail. Legacy
bounded ladder after all fixed US, UK, and AU numbers fail: cheapest available
different-country `<YOUR_SMS_PROVIDER>` `opt19` number first, then the
target's exact service code. The helper enforces USD 2.00 per number and at
most three allocations per target account. Cancel a number immediately when
the site rejects it. Block it after 580 seconds with no SMS. Record quote,
order, and cleanup evidence. SMS verification that no available number can
receive after the owned US, UK, `<YOUR_SMS_PROVIDER>` AU, AU device SIM, and
bounded fallback is a hard blocker for that ladder, not for the phase.

## MFA and TOTP persistence

Do not enable optional MFA merely for setup. If signup, onboarding, login, or
usable product access requires MFA, complete it with a researcher-owned factor
and make the account reusable before calling it confirmed.

- `MFA_METHOD_A/B` is one of `none`, `email-otp`, `sms-otp`, `totp`, `push`,
  `passkey`, `webauthn`, or a precise vendor method.
- TOTP: capture the full `otpauth://` URI or visible manual Base32 secret
  before confirming enrollment. QR only: decode locally with `zbarimg`; never
  an online QR/TOTP service; a retained QR screenshot is not the only copy.
  Store each account's seed as a distinct Secure Vault entry. Generate the
  confirmation code locally (`oathtool --totp -b ...` from the vault value)
  and verify one generated code succeeds. Never save an expired six-digit
  code as a credential, and never write the seed into the recipe or contract —
  those record only that it is saved and where.
- Capture every recovery/backup code when issued, separately per account, in
  the vault. If a code is used, mark that exact code consumed in every saved
  record. Contract/recipe record counts only, never values.
- Email/SMS MFA: save method, full researcher-owned destination, and inbox
  retrieval route. Do not save transient OTP values.
- Push/passkey/WebAuthn/device-bound: record enrolled device/profile and
  recovery path. No reusable factor or recovery path → label
  `MFA session-only`, keep the authenticated profile, but do not count it as
  durable reusable access or `usable=true` critical capacity.
- A and B have separate factors and seeds. Never enroll both with one TOTP
  secret or treat A's recovery codes as B's. The registrar returns B's
  reusable material only through the vault handoff, never in prose or `raw/`.
