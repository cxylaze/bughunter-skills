# Phase 07 detail: prerequisite, credential, and disproof gates

Open this file before working a `CANDIDATE`, any exposed-credential finding, or
any finding whose delivery depends on a missing identifier, token, role, state,
or victim action. The local safety override in `SKILL.md` wins over this
legacy reference: researcher-owned dummy accounts and authorized in-scope
assets only, no real-user data or funds, and no signup, transaction, or
submission without explicit related approval.

## CANDIDATE prerequisite-first gate

Applies only when P06 triage marked the finding `CANDIDATE`.

- Treat it as conditionally valid, not as a DIG finding. Work only on the named
  unresolved prerequisite first.
- Test the concrete P06 prerequisite-first sources, then any directly adjacent
  obvious source needed for a genuine bounded conclusion. For a missing victim
  UUID that means attacker-visible list, search, autocomplete, sharing,
  mention, public-profile, redirect, error, GraphQL, client, webhook,
  related-object, and predictability paths relevant to this target. Reading the
  value from victim Account B is never attacker acquisition.
- While the prerequisite is unresolved: no general escalation brainstorming, no
  final-report screenshots, no `v2/`, no report polishing, no different impact.
- If P06 recorded a safety or scope `Validation constraint`, exhaust only safe
  owned-account and in-scope alternatives. Never touch a real user, third-party
  tenant, internal-only system, prohibited credential, or real transaction to
  force a conclusion. If the exact material question remains vendor-only, write
  `<finding>/v1/BLOCKED.md` with reason `safety_or_scope_limited_vendor_validation`, the
  target evidence supporting the consumer, role, or action, and the single
  verification the vendor must perform. That is BLOCKED, not DISPROVEN.
- If the prerequisite becomes `REACHABLE`, preserve the exact acquisition
  evidence, add the acquisition step to the prerequisite ledger, then enter the
  normal prove-and-escalate steps. Reproduce the primitive from the real
  attacker starting state.
- If a genuine bounded search meets the P06 disproof stop condition, stop at
  once. Write `<finding>/v1/DISPROVED.md` with the primitive that worked, the
  exact prerequisite tested, every acquisition source checked, the evidence,
  and why a real attacker cannot complete the chain. Move the folder to
  `$YOUR_DIG_ROOT/NA-DISPROVED/`. No unrelated escalation or v2 work.
- If the prerequisite cannot be decided because of an environment or access
  problem, write `<finding>/v1/BLOCKED.md` with the exact attempted sources and
  the required unblock, and return BLOCKED. Lack of time or one negative
  request is not disproof.

## Credential-validation gate

Applies to any finding whose subject is an exposed password, API key, client
secret, signing key, session token, refresh token, or similar credential.
Never paste or store the value in a prompt, report, log, or `sensitive/` file;
refer to it by label and evidence path, and use Secure Vault or manual takeover
for any permitted check.

- A credential finding cannot become `PROVEN`, create a submission-ready v2, or
  enter general escalation without sound minimal liveness or authentication
  evidence with a negative control. A secret-looking string and a plausible
  first-party source are not enough.
- Existing v1 evidence satisfies the gate only when it contains a sound minimal
  liveness or authentication differential with negative controls. Verify that
  stored evidence and the current public exposure source. Do not replay the
  live credential merely to reproduce the same established fact.
- Otherwise perform the minimum permitted liveness or authentication check.
  Preserve the response and a wrong-secret, fabricated-id, or revoked-value
  control where safe.
- For a disabled account or client, controls must establish that the published
  artifact is owner-issued and tied to that real account or client. A response
  that checks account state before checking the supplied secret does not
  establish credential liveness. Do not attempt re-enablement, password reuse,
  OTP reuse, or another account.
- If program rules prohibit the minimal check, or it could enter protected data
  or a third-party resource, write `<finding>/v1/BLOCKED.md` with reason
  `credential_validation_prohibited` and the exact vendor-side check required.
  Do not convert the finding to DISPROVEN because responsible testing stopped.
- If safe controls establish that the value is revoked, invalid, a placeholder,
  or unrelated to the owner, record that evidence and follow the normal
  DISPROVEN or below-floor path.
- Record `Credential liveness: CONFIRMED | INVALID | BLOCKED` and cite the
  evidence and negative control in the validation artifact and, when created,
  `ESCALATION-LOG.md`. Only `CONFIRMED` may continue to `PROVEN`.
- After liveness, escalate authority under the bounded non-destructive
  standard; a credential finding is not exempt. Liveness proves the value is
  real, not that it matters. Prove what it authorizes in this order:
  (a) authority probes that retain no payload: wildcard or namespace
  subscribe, attach, or listen status, capability negotiation and ceilings,
  token TTL bounds, denied-operation controls, metadata or introspection
  endpoints; (b) exercise against researcher-owned objects: own account,
  channel, record, tenant; (c) only where the program and the user's explicit
  approval allow it, at most three bounded cross-entity confirmations with a
  lawful identifier, recording only what proves the boundary (event names,
  counts, identifiers) and discarding bulk payloads. Under the local override,
  never use real-user data to make this proof.
- Still banned: bulk or sustained access to other tenants' data, privileged
  actions on objects the researcher does not own (publishing into their
  channels, modifying their records, managing their resources), credential
  reuse on other accounts, and entering a third-party tenant to browse it.
- A missing prerequisite such as a real channel, tenant, or record identifier
  is an escalation objective under the missing-prerequisite mandate, never a
  reason to stop at liveness. Hunt lawful acquisition first: approved
  self-serve registration, own-account state, public ID leaks, predictable
  identifier formats, related unauthenticated responses.

## Owned-test-account trap

Mandatory for every IDOR, cross-tenant, or "access victim's X" finding. Owning
Accounts A and B is a test harness, not an attacker capability. A real attacker
controls only their own account and does not have the victim's credentials,
email, session, or opaque identifiers. Prove both preconditions live:

1. **Authz broken (the mechanic):** A can reach B's resource given its
   identifier. Owning A and B proves this; that is what the accounts are for.
2. **Identifier obtainable (the delivery):** an attacker who controls only
   their own account, or nothing, can learn a victim's identifier. The v2 PoC
   must obtain it from a source that does not require victim control:
   sequential, low-entropy, or predictable IDs the attacker enumerates, or the
   ID leaking somewhere attacker-reachable (list, search, members,
   autocomplete, profile endpoint, JS bundle, error message, redirect, OAuth
   callback, public page). Reading the victim's ID, email, or token out of
   Account B's own session or dashboard is zero evidence for this half.

If the identifier is sequential or otherwise predictable, delivery is satisfied
even if the pattern was first inferred from A's and B's own IDs, because a real
attacker enumerates the same range. If it is a UUIDv4 or UUIDv5 or another
high-entropy opaque token and the search below finds no attacker-reachable
leak, it is not enumerable: delivery fails and the finding is DISPROVEN however
clean the authz break is. Name the missing primitive in `DISPROVED.md`, for
example "victim resourceId is UUIDv4; searched X, Y, Z for a leak; none found;
not enumerable". The same rule kills any finding that assumes the attacker
starts with the victim's email, username, password, or session.

## DISPROVEN examples

These are DISPROVEN, not PROVEN, however clever the bug looks, when permitted
testing reaches the technical negative result. They do not apply when policy,
safety, KYC, payment, internal-only access, or third-party access prevents the
decisive test; that is BLOCKED.

- XSS, HTML injection, or open redirect with no proven delivery vector: no
  reflected sink reachable by an attacker-controlled URL, no stored sink
  another user actually renders, no clickjacking or postMessage path that can
  actually be driven.
- IDOR or access-control bugs requiring a victim identifier (UUID, account ID,
  internal token, opaque slug) with no real way for an attacker to obtain one:
  no enumeration, leak endpoint, public listing, or predictable pattern.
  "Attacker guesses a UUID" is not a delivery path.
- CSRF, clickjacking, or request forgery where the vulnerable action requires
  state (CSRF token, nonce, referer, custom header) the attacker cannot obtain
  or forge cross-origin.
- SSRF or injection whose input sink is unreachable from the attacker
  (admin-only, internal-network-only, a role that cannot be obtained) with no
  chain to reach it.
- Auth bypasses requiring a token, cookie, or signed blob whose provenance
  cannot be explained: it appeared in the session and no attacker path to one
  is shown.
- Rate-limit, account-lockout, or brute-force-protection findings where the
  missing control is real but the brute force never reached an outcome: no
  valid credential, reset OTP, 2FA code, or token actually guessed, no real
  account compromised, no enumeration oracle run against a real population.
  "Endpoint never locks", "no CAPTCHA", "unlimited attempts", or "rate limit
  keyed on spoofable X-Forwarded-For" are hardening misses on their own. A
  brute force that cannot start because no valid target exists (no enumerable
  admin email, no pending OTP, self-registration walled) is DISPROVEN, not
  Medium. The PROVEN bar: a low-entropy secret (for example a 4 to 6 digit OTP
  with long or no expiry), a demonstrated unthrottled path, and a reachable
  real target the guess can be driven against. Under the local override, do
  not run guessing or enumeration unless cxylaze bug hunter explicitly approves that exact
  bounded test and the program allows it; then show the math and, where
  non-destructive, the actual successful guess. Anything short of a demonstrated
  compromise is DISPROVEN; do not ship the control failure alone as Medium.
  **Exception where the missing control is the impact:** when unthrottled
  guessing directly extracts value, the rate-limit gap is the whole finding.
  Canonical case: gift-card, voucher, coupon, or promo-code enumeration against
  a low-entropy code space, where unthrottled guessing returns valid codes
  carrying real redeemable balance. Same for any endpoint where the enumerable
  secret itself is the prize. Prove it with a real hit non-destructively, or
  the demonstrated enumeration rate against the code-space size showing valid
  codes are reachable, and escalate fully rather than disproving it. Do not
  redeem or spend value without explicit approval.
- Any chain step prefixed with "assuming the attacker has X" where X is not
  itself proven obtainable in this report.

Rule of thumb: if the v2 reproduction includes "obtain victim's UUID" or
"assume attacker has token" without a concrete, demonstrated, in-scope way to
do that, the finding is DISPROVEN. Escalation that needs a missing primitive is
speculation. Name the missing primitive in `DISPROVED.md` with what was tried.
A real XSS sink with no delivery, and a real IDOR on a UUID-keyed resource with
no UUID leak, are both DISPROVEN for this workflow. Only findings whose full
attacker path is demonstrated ship.

## Hunt for the missing primitive before concluding

Do not give up at "no delivery method found" without a genuine search. For each
missing primitive, exhaust the obvious sources before downgrading, and document
the search in `DISPROVED.md` (for example "looked for victim accountId in:
`/api/users`, `/api/search`, `/api/org/members`, public profile JSON, GraphQL
introspection, JS bundles, sitemap, robots.txt; none returned other users'
IDs"). A short search that found nothing beats no search.

- **Missing victim ID (UUID, accountId, email, slug):** the source must be
  reachable by an attacker who controls only their own account. Check every
  authenticated endpoint returning lists, members, search results,
  autocomplete, suggestions, sharing dialogs, mentions, public profiles,
  sitemaps, robots.txt, JS bundles, GraphQL introspection, error messages,
  redirect URLs, referer leaks, OAuth callbacks, and webhook payloads. Try
  unauthenticated enumeration. Check predictability: sequential,
  timestamp-based, low-entropy. Predictable means enumeration is delivery.
  UUIDv4 or UUIDv5 or other high-entropy with no leak is not enumerable. Look
  at related resources the attacker can access (own org, shared docs, public
  APIs) for cross-references to the victim ID.
- **Missing XSS or HTML-injection delivery:** check every place the sink input
  is set: URL params (GET reflection), form fields, profile fields rendered to
  other users, file-upload filenames, import flows (CSV, JSON), webhook bodies,
  email-rendered fields, OAuth state, error pages, 404 handlers, search-result
  rendering, comment, note, and mention systems, admin views rendering
  attacker-controlled data.
- **Missing CSRF token or nonce:** check whether the token is predictable,
  leaked in a GET response, missing on some endpoints, accepted as empty,
  accepted from a different user, accepted across origins, or bypassable via
  XHR or fetch with a custom content type.
- **Missing role or admin access:** check whether the role can be self-granted,
  granted via IDOR on a settings endpoint, bypassed by a different API version,
  reached from a lower role via parameter pollution or header injection, or
  exposed unauthenticated on an internal endpoint.
- **Missing token or signed blob:** check leaks in logs, referer, postMessage,
  JS bundles, third-party redirects, OAuth flows, and error responses, and
  whether it can be forged or replayed.
