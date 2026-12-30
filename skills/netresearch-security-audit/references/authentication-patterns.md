<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Authentication and Session Security Patterns

Authentication verifies a user is who they claim to be; weaknesses are OWASP
A07:2021 (Identification and Authentication Failures). This reference covers
password hashing, sessions, JWT, MFA, rate limiting, and framework
implementations (TYPO3, Symfony, Laravel). Full PHP code is in the detail
files at the end.

## Password Hashing

Always use `password_hash()` / `password_verify()`, never raw hashes:
`md5()`, `sha1()`, `hash('sha256', $salt . $password)` (still fast even salted),
and `crypt()` with a weak algorithm (e.g. `$1$` MD5-based) are all trivially
crackable with rainbow tables/GPUs.

- **Preferred: `PASSWORD_ARGON2ID`** (PHP 7.3+ with libargon2), resistant to
  side-channel and GPU attacks. Defaults: `memory_cost` 65536 KiB (64 MiB),
  `time_cost` 4, `threads` 1.
- **Fallback: `PASSWORD_BCRYPT`**, cost 12 (tune to ~250 ms). Beware its
  72-byte input limit: longer passwords are silently truncated.
- **`PASSWORD_DEFAULT`** lets PHP pick (currently bcrypt; may change).
- **Transparent upgrade:** after a successful `password_verify()`, if
  `password_needs_rehash($hash, PASSWORD_ARGON2ID, $options)` is true, rehash
  and persist. Flag audits where `password_verify` is used but
  `password_needs_rehash` never is.

### Timing-safe comparison

Never compare hashes/tokens with `==`, `===`, or `strcmp()` — they leak how
many bytes match (and `strcmp` has type-juggling issues). Use
`hash_equals($known, $submitted)`, including for HMACs:
`hash_equals(hash_hmac('sha256', $payload, $secretKey), $submittedSignature)`.

## Session Security

**Fixation:** if an attacker can set the session ID before login, they can
reuse it after. Always `session_regenerate_id(true)` after any authentication
state change — the `true` deletes the old session data and is critical. On
login store user, `authenticated`, IP, user-agent, and `last_activity`.
Validate: `authenticated === true`, IP unchanged (else logout — hijack
signal), idle ≤ 1800 s (30 min, else logout); refresh `last_activity`.
Logout: clear `$_SESSION`, expire the cookie with its original
path/domain/secure/httponly/samesite params, then `session_destroy()`.

**Configuration** (php.ini, or `ini_set()` before `session_start()`):

```ini
session.use_cookies = 1
session.use_only_cookies = 1     ; no URL-based session IDs
session.use_trans_sid = 0
session.cookie_httponly = 1      ; no JavaScript access
session.cookie_secure = 1        ; HTTPS only
session.cookie_samesite = Lax    ; Strict is stronger, may break OAuth
session.sid_length = 48          ; minimum 32
session.sid_bits_per_character = 6
session.gc_maxlifetime = 1800    ; 30 min server-side
session.cookie_lifetime = 0      ; deleted when browser closes
session.use_strict_mode = 1      ; reject uninitialized session IDs
```

## JWT Best Practices

Never decode the payload without verifying, never accept `"alg": "none"` or
a mix such as `['HS256', 'RS256', 'none']`, and never take the algorithm from
the token header (attacker-controlled). That enables algorithm confusion: switching
RS256→HS256 and using the public key as the HMAC secret. Pin the algorithm to
the key, e.g. Firebase: `JWT::decode($token, new Key($publicKey, 'RS256'))`,
then validate claims: `iss` and `aud` match expected values, `exp` present
and in the future (the library checks it, verify anyway), `nbf` not in the
future. Issue with `iss`, `sub`, `aud`, `iat`, `nbf`, `exp` (example TTL
3600 s), and `jti` = `bin2hex(random_bytes(16))` for revocation; sign RS256.

## Multi-Factor Authentication (TOTP)

TOTP (RFC 6238) via a vetted library (`spomky-labs/otphp` or
`robthree/twofactorauth`), never hand-rolled. Enrollment: generate the secret,
set label (user email) and issuer, show the provisioning URI
(`otpauth://totp/...`) as a QR code, and store the secret **pending and
encrypted** — never log it, never expose the raw secret if a QR code is
available. Activate only after the user proves possession with a valid code.
Verify with window 1 (±1 step, 30 s clock drift). Backup codes: 10 codes,
8-char uppercase hex (`random_bytes(4)`), shown once, stored hashed
(`password_hash(..., PASSWORD_BCRYPT)`), never plaintext.

## Rate Limiting and Lockout

Check limits **before** attempting authentication, by both IP and username —
IP stops one host brute-forcing many accounts, username stops a distributed
attack on one account. Reference limits: 20 attempts/IP (15-min decay),
5/user (30-min lockout); log exceedances, return a generic "try again later"
with retry seconds. Record failures with expiry; on success clear the user
counter but **not** the IP counter.

Progressive DB lockout alternative: count `failed_login_attempts` +
`last_failed_login`, set `locked_until` per schedule — 3 failures → 60 s,
5 → 300 s, 10 → 1800 s, 20 → 86400 s — log locks, reset count and lock on
success.

## Framework-Specific Solutions

**TYPO3.** Auth services run as a priority chain; `authUser()` returns
≥200 authenticated (stop), ≥100 not authenticated (next service), >0
authenticated (continue), ≤0 failed (stop). Hash via
`PasswordHashFactory->getDefaultHashInstance('FE')` (`checkPassword()`,
`isValidSaltedPW()` / `getHashedPassword()` for upgrades; Argon2id default
since v9, core rehashes automatically). Check `$GLOBALS['BE_USER']->isAdmin()`
and `->check('tables_modify', $table)` before protected operations. Sessions
via `SessionManager` / `$GLOBALS['TSFE']->fe_user->setAndSaveSessionData()`.
Login rate limiting since v11: `$GLOBALS['TYPO3_CONF_VARS']['BE'|'FE']['loginRateLimit']`,
default 5 attempts per 15 minutes.

**Symfony.** `security.yaml`: `password_hashers: { algorithm: auto }`
(Argon2id, bcrypt fallback); firewall `lazy: true` with provider and custom
authenticator; `login_throttling: { max_attempts: 5, interval: '15 minutes' }`;
`remember_me` with secret, `secure`, `httponly`, `samesite: lax`;
`access_control` for `^/admin` (ROLE_ADMIN) and `^/profile` (ROLE_USER).
Authenticator (6+): `Passport(UserBadge, PasswordCredentials,
[CsrfTokenBadge('authenticate'), RememberMeBadge])`. Fine-grained checks via
Voters: VIEW = public or owner, EDIT = owner, DELETE = owner or ROLE_ADMIN.

**Laravel.** `config/hashing.php`: driver `argon2id`, memory 65536, threads 1,
time 4. `RateLimiter::for('login', ...)` = `Limit::perMinute(5)` keyed by
`ip|email`, applied as `throttle:login`. Authorization via Gates/Policies:
update = owner, delete = owner or admin; enforce with `$this->authorize()`.

## Detection Patterns

Grep for: `md5(`/`sha1(`/`hash('sha256'` on passwords and `crypt(`;
`password_verify` without `password_needs_rehash`; `session_start` without
`session_regenerate_id`; insecure session ini values (httponly/secure/
use_only_cookies off, use_trans_sid on); `===`/`strcmp` on token/hash/hmac
vs `hash_equals`; `JWT::decode` without `new Key(`, `'none'`, mixed
HS256/RS256; absence of `totp|two.factor|2fa|mfa|otp` / OTPHP /
TwoFactor / GoogleAuthenticator (missing MFA). Exact commands are in the
detection detail file.

### SAML Login CSRF (Unsolicited Responses)

Detect with greps for `processResponse(`/`->isValid(`, `getLastRequestID`/
`->login(`, and `rejectUnsolicitedResponsesWithInResponseTo`.

**Finding:** the Assertion Consumer Service calls php-saml `processResponse()`
or `Response::isValid()` with no request ID, so any response validly signed by
the IdP logs the browser in. An attacker with their own IdP account posts
their response from the victim's browser, and the victim works in the
attacker's account (login CSRF, CWE-352). Assertion-replay protection does
not prevent this; each response is fresh.

**Expected:** after `login()` with `$stay = true` the SP stores
`Auth::getLastRequestID()` for this browser and passes it to
`processResponse($id)` / `isValid($id)`, which then also rejects a response
without `InResponseTo`. `strict` is `true`: without strict mode php-saml skips
the `InResponseTo` comparison even when it receives the request ID.
`security.rejectUnsolicitedResponsesWithInResponseTo` is on; it only rejects a
response with `InResponseTo` when no ID was passed, so it binds nothing alone.
IdP-initiated login (no `InResponseTo`) is an explicit opt-in, and the opt-in
is no mitigation: no request ID binds an unsolicited response to the browser,
so login CSRF stays open for every settings record that enables it. Report
enabled IdP-initiated login as a finding unless the owner accepted that risk
in writing. The IdP's POST to the ACS is cross-site, so a session cookie with
`SameSite=Lax` (TYPO3 FE default; BE is `Strict`) is not sent with it: the ID
needs its own cookie with `SameSite=None; Secure; HttpOnly`, HMAC-signed and
valid for minutes. Over HTTPS the cookie name carries the `__Host-` prefix: a
signed value is not bound to the browser, so an attacker who can set cookies
for the host (a sibling subdomain with `Domain=`, or plain HTTP without HSTS)
could otherwise plant the cookie of their own login. Where IdP-initiated
login is switched on and the IdP signs only the assertion, the outer
`InResponseTo` can be deleted, and php-saml then skips the
`SubjectConfirmationData/@InResponseTo` comparison: read that attribute too
and treat it like an outer one. Reference fix:
[lufox-digital/t3x-nr-saml-auth#136](https://github.com/lufox-digital/t3x-nr-saml-auth/pull/136).

## Testing Patterns

Assert: Argon2id hashes start `$argon2id$` and verify; a bcrypt (cost 10)
hash needs rehash against Argon2id; `hash_equals` accepts equal, rejects
different; session ID changes on login regeneration; cookie params httponly +
secure + SameSite Lax/Strict; rate limiter blocks after 5 user failures and
clears the user counter on success. PHPUnit code is in the detection detail
file.

## Remediation Priority

| Severity | Finding | Timeline |
|----------|---------|----------|
| Critical | MD5/SHA1 password hashing | Immediate |
| Critical | Missing session regeneration after login | Immediate |
| Critical | JWT algorithm confusion vulnerability | Immediate |
| High | No rate limiting on authentication endpoints | 24 hours |
| High | Missing account lockout | 24 hours |
| High | Timing-unsafe token comparison | 48 hours |
| Medium | No password rehashing on algorithm upgrade | 1 week |
| Medium | Missing MFA support | 2 weeks |
| Medium | Insecure session cookie configuration | 1 week |
| Low | No idle session timeout | 2 weeks |

## Fixes That Change Which Identity Reads

A frequent fix for broken access control moves a read from a privileged
service account to the signed-in user's own credentials, so that the
directory or database enforces what the user may see. The fix closes the leak
and opens two new sets of behaviour. A review of such a fix covers both,
besides the question whether any data still leaks.

**The new failure outcomes.** The read can now fail for reasons the service
account never hit. Give each one its own response:

| Outcome of the read under the user's credentials | Response |
|---|---|
| The backend rejects the credentials (password changed or expired, account locked) | End the session; an API answers 401, a browser page redirects to the login page |
| The backend accepts the credentials but denies this read (LDAP `insufficientAccessRights`, or `noSuchObject` where the access rules hide the entry; SQL `permission denied`) | Answer 403 or show the object as not visible; keep the session |
| The backend is unreachable or times out | Answer 503 and keep the session; the next request can succeed |
| The read succeeds with an empty result (a denied search can also arrive this way) | Render the empty state; do not treat it as a failure |

Tell the outcomes apart by the backend's error code, not by the fact that the
read failed. A handler that maps the first and third outcome to one response
either logs users out during an outage or keeps a dead session alive; one
that ends the session on a denied read logs users out whenever they open
something they may not see. A handler that treats an empty result as an error
shows an error page instead of the empty state.

Reading as the user on every request usually means the application keeps the
user's password server-side, for example in the session store. That is a new
copy of a secret: review where it is stored, who can read it, and when it is
deleted.

**Every copy of the result.** List each place the old read's result was kept:
an in-process cache, a per-user snapshot, a rendered-page cache, an ETag. For
each copy, check four things:

- Its key cannot be produced by another user. Take the identity part of the
  key from the authenticated session, never from request data. Encode the
  other parts without ambiguity, for example as a length-prefixed or
  JSON-encoded list of every (name, value) pair in request order. Sort the
  pairs only where the endpoint's result does not depend on their order;
  reordered requests then share a key.
- A write by the user updates the copy the next request reads, not only the
  copy of the current request.
- A write applied to a stale copy stays correct: adding a member who is
  already present, or removing one who is already gone, is a no-op.
- Entries the service account wrote before the fix deployed cannot be served
  afterwards: flush the store on deploy, or change the key format so old
  entries never match.

Logout, the session end in the first table row, and a password change made
through the application clear the copies keyed to that user. A change made
outside the application, directly in the directory, reaches the copies only
when they expire: state their lifetime in the release notes.

## Related References

- `owasp-top10.md` — A07:2021 Identification and Authentication Failures
- `api-key-encryption.md` — secure key storage patterns
- `security-logging.md` — logging authentication events
- PHP password hashing: https://www.php.net/manual/en/function.password-hash.php
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

## Detail Files

- `~/workspace/custom-skills/netresearch-security-audit/references/authentication-implementation-examples.md`
  — PHP examples for password hashing/rehashing, timing-safe comparison,
  session authenticator/config, and JWT validator/issuer. Open with
  `muse.read` when implementing or reviewing that code.
- `~/workspace/custom-skills/netresearch-security-audit/references/authentication-mfa-rate-framework-examples.md`
  — PHP examples for TOTP/MFA enrollment, rate limiter, lockout service, and
  TYPO3/Symfony/Laravel classes. Open with `muse.read` when implementing or
  reviewing that code.
- `~/workspace/custom-skills/netresearch-security-audit/references/authentication-detection-testing.md`
  — exact audit grep commands and PHPUnit tests for hashing, sessions, and
  rate limiting. Open with `muse.read` when running an audit or writing tests.
