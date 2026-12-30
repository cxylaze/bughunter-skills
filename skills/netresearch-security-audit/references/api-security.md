<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# API Security Reference (OWASP API Top 10 - 2025)

APIs expose business logic and sensitive data over HTTP. This reference gives the
detection patterns and prevention rules for each OWASP API Security Top 10 (2025)
category, plus GraphQL- and REST-specific concerns. Full vulnerable/secure PHP
examples live in the detail files listed at the end — open them when implementing
or auditing a specific category.

## API1:2025 - Broken Object-Level Authorization (BOLA)

An endpoint accepts an object ID from the client without verifying the
authenticated user may access that object. The most prevalent and impactful API
vulnerability.

Detect: resource IDs in routes (`/api/v1/orders/{id}`) with no ownership check;
controllers calling `find($id)` / `findOneBy(['id' => $id])` unscoped to the
current user; missing authorization middleware or voter/policy checks;
sequential/predictable IDs inviting enumeration.

Prevent: scope every query to the owner (`findOneBy(['id' => $id, 'userId' => $user->getId()])`,
returning 404 when absent), enforce a Symfony voter (`denyAccessUnlessGranted('VIEW', $order)`)
or Laravel policy (`$this->authorize('view', $order)`), or best, make the
repository scope automatically so no endpoint can forget the check.

## API2:2025 - Broken Authentication

APIs rely on tokens (JWT, API keys, OAuth2 bearer) rather than session cookies.
Weaknesses: missing token expiration, weak generation, insecure storage, missing
validation.

Detect: API keys in URL query parameters (they land in server/proxy logs, browser
history, referer headers); missing or excessively long JWT `exp`; weak secrets or
the `none` algorithm; keys that never expire and cannot be rotated; no brute-force
protection on auth endpoints; tokens not validated on every request.

Prevent: send keys in the `Authorization: Bearer` header, never the query string.
JWTs get `iss`, `sub`, `iat`, `nbf`, a short `exp` (example: 15-minute access
token, 7-day refresh), and a unique `jti` (`bin2hex(random_bytes(16))`) for
revocation, signed with a ≥256-bit secret from a secure random source, with the
algorithm pinned on decode (`new Key($secret, 'HS256')` in firebase/php-jwt ≥6.0;
older versions or a plain string key do not enforce it, enabling `alg: none`
forgery). Generate API keys with `random_bytes(32)` (256 bits), never
`md5(uniqid())` or `base64_encode($userId . ':' . time())`, and store only the
SHA-256 hash.

## API3:2025 - Broken Object Property Level Authorization

Combines mass assignment (accepting all request-body fields) and excessive data
exposure (returning more than the client needs). Accept only known allowed
fields; return only fields the client is authorized to see.

Detect/prevent, input: a setter loop over the whole body lets an attacker send
`{"role": "admin", "is_verified": true}`; Laravel `User::create($request->all())`
without `$fillable`/`$guarded` allows `is_admin`. Use an explicit allowlist
(e.g. `['name', 'email', 'bio']`) or `$fillable` excluding `role`, `is_admin`,
`email_verified_at`.

Detect/prevent, output: returning `$user->toArray()` leaks `password_hash`,
`internal_notes`, `ssn`. Return a DTO with only intended fields, or Symfony
serialization groups (`user:read` vs `user:admin`; `passwordHash` in no group,
so never serialized).

## API4:2025 - Unrestricted Resource Consumption

No limits on request rates, payload sizes, pagination, or query complexity means
denial of service and resource exhaustion: large payloads, massive result sets,
request flooding.

Detect: no rate-limiting middleware; pagination with no maximum page size
(`?limit=1000000` dumps the database); no body-size limits; no GraphQL
depth/complexity limits; expensive operations (search, export, reports)
unthrottled.

Prevent: clamp pagination (example: default 20, max 100, page ≥ 1, with
`page`/`limit`/`total`/`pages` metadata). Rate-limit per authenticated user,
falling back to IP, returning 429 with `Retry-After` and `X-RateLimit-Limit` /
`X-RateLimit-Remaining` (examples: 60 requests/60 s middleware; Symfony fixed
window 100/minute, sliding window 1,000/hour for search).

## API5:2025 - Broken Function-Level Authorization

Admin or privileged endpoints reachable by regular users — the routes exist
even though no UI links to them.

Detect: `/api/admin/users` with no admin role check; per-method requirements not
enforced (GET fine, DELETE must be restricted, both in one handler); reliance on
client-side role checks or UI hiding; missing role/permission middleware on route
groups.

Prevent: role middleware on the whole admin route group (Symfony
`#[IsGranted('ROLE_ADMIN')]` on the controller class, Laravel
`['auth:sanctum', 'role:admin']` group) plus per-method checks where methods
differ in privilege; regular-user groups simply do not expose DELETE.

## API6:2025 - Unrestricted Access to Sensitive Business Flows

Registration, purchasing, coupon redemption, and password reset are abused by
automation even when each request is individually authorized.

Detect: high-value endpoints without CAPTCHA or proof-of-work; coupon endpoints
without per-user limits; signup without email-verification throttling;
checkout without device fingerprinting or velocity checks; ticket/reservation
systems open to scalping bots.

Prevent (coupon example): verify CAPTCHA, rate-limit attempts per user
(example: 5/hour), reject a coupon the user already redeemed, and enforce the
global `maxRedemptions` cap before applying the discount.

## API7:2025 - Server-Side Request Forgery (SSRF)

An endpoint accepts a URL from the client and requests it server-side without
validation — especially dangerous in cloud environments where metadata endpoints
expose credentials. For cloud metadata attacks, DNS rebinding, redirect bypasses,
and secure URL validation, see [modern-attacks.md](modern-attacks.md).

API-specific patterns: webhook registration storing an unvalidated
`callback_url` (attacker registers `http://169.254.169.254/latest/meta-data/`);
avatar import doing `file_get_contents($url)` on a client-supplied URL. Validate
against an allowlist and block internal networks before storing or fetching.

## API8:2025 - Security Misconfiguration

CORS misconfiguration, verbose errors, unnecessary HTTP methods, missing security
headers, debug mode in production.

- CORS: never reflect an arbitrary `Origin` with credentials. (`*` with
  credentials is rejected by browsers; reflection is the real-world flaw.) Use an
  explicit origin allowlist, set allowed methods/headers and `Access-Control-Max-Age`
  (example 86400), answer `OPTIONS` with 204.
- Errors: never return stack trace, file path, or SQL query in production. Log
  server-side with a correlation ID (`bin2hex(random_bytes(8))`); production
  returns a generic message plus that `error_id`; detail only in `dev`.
- Methods: restrict per endpoint (`methods: ['GET', 'PUT']`); everything else,
  including TRACE, gets 405.
- Headers on JSON responses too (see [security-headers.md](security-headers.md)):

```
Content-Type: application/json; charset=utf-8
X-Content-Type-Options: nosniff
Cache-Control: no-store
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: DENY
```

## API9:2025 - Improper Inventory Management

Old versions, undocumented/shadow endpoints, and debug routes are hidden attack
surface.

Detect: `/api/v1/` and `/api/v2/` both live, older one missing fixes applied to
the newer; undocumented endpoints found by brute force or documentation leaks;
debug/test endpoints in production (`/api/debug`, `/api/test`, `/_profiler`,
a `phpinfo()` route, a test login with hardcoded credentials); docs out of sync
with actual endpoints; staging/sandbox sharing production data.

Prevent: deprecation middleware — removed versions return 410 Gone with a
migration-guide link, deprecated ones carry `Deprecation: true`, a future
`Sunset` date, and a `Link: <...>; rel="successor-version"` header. Gate
debug/test routes behind the environment (`APP_ENV === 'dev'`, Symfony `when()`
route files). Apply security middleware and patches to **all** active versions,
not just the latest.

## API10:2025 - Unsafe Consumption of APIs

Third-party API data is untrusted input: providers can be compromised, return
unexpected data, or be MITM'd if TLS is not enforced.

Detect: responses used without validation/sanitization; TLS verification
disabled (`'verify' => false`); no outbound timeouts; responses rendered
unescaped; deserialization without schema validation.

Prevent (payment example): enforce TLS verification, set timeouts (example:
10 s total, 5 s connect), reject non-200, decode with `JSON_THROW_ON_ERROR`, and
validate every field before use — status against an allowlist
(`success`/`failed`/`pending`), transaction ID against a format regex
(`^[a-zA-Z0-9_-]{10,64}$`), charged amount equal to the order total.

## GraphQL-Specific Security

One endpoint serving arbitrary query shapes amplifies several vectors.

- Introspection in production reveals every type, field, mutation, and argument
  (`{ __schema { types { name fields { name } } } }`). Disable it in prod
  (webonyx/graphql-php: `DisableIntrospection` validation rule).
- Depth/complexity: nested `users { posts { comments { author { ... } } } }`
  causes exponential load. Enforce limits (examples: `QueryDepth(7)`,
  `QueryComplexity(200)`).
- Batching: many login mutations in one HTTP request bypass per-request rate
  limiting. Cap batch size (example: 5); when middleware reads the PSR-7 body
  to count, rewind the stream before and after so downstream handlers still see
  it, and return 400 on invalid JSON.
- Field suggestions leak the schema even with introspection off
  (`Cannot query field 'pasword' ... Did you mean 'password_hash'?`). Strip the
  "Did you mean …?" tail with a custom error formatter in production.
- N+1 resolvers (one posts query per user) become a DoS vector; batch with the
  DataLoader pattern (one `IN (...)` query, grouped by parent ID, via `Deferred`).

## REST-Specific Security

- Versioning: covered under API9 — shared auth/rate-limit/CORS middleware on the
  whole `/api` group covers every version; check RBAC and patches (e.g. an SQL
  injection fix in v2) are not missing from v1.
- Content-Type: validate it, or parser confusion follows. PHP parses only
  `application/x-www-form-urlencoded` and `multipart/form-data` into `$_POST`;
  JSON/XML need manual or framework decoding, and a decoder silently accepting
  `text/xml` risks XXE. Enforce an allowlist (`application/json`, optionally
  `; charset=utf-8`) on POST/PUT/PATCH, rejecting others with 415.
- HATEOAS: response links help attackers map the surface, and links built from
  request data point wherever a spoofed Host header says. Build links from a
  configured base URL (`https://api.example.com`), and only include action links
  (e.g. `cancel`) when the action is actually available.

## Prevention Checklist

Authentication and authorization:

- [ ] Authenticate every endpoint, deny-by-default; validate tokens every request
- [ ] Object-level checks on every resource access; scope queries by owner in the repository
- [ ] Function-level role checks on admin/privileged endpoints, per method where needed
- [ ] Access tokens ≤15 minutes with refresh-token rotation; support revocation
- [ ] Keys/tokens from a CSPRNG; store API keys hashed; transmit via `Authorization` header only
- [ ] Pin JWT algorithm verification; reject `none`

Input, output, and consumption:

- [ ] Allowlist request-body fields; DTOs/serialization groups for responses
- [ ] Validate `Content-Type` (415 otherwise); cap body size at server and app level
- [ ] Validate/sanitize third-party responses; verify TLS and set timeouts outbound
- [ ] Validate webhook/callback URLs against SSRF before storing or fetching

Rate limiting and configuration:

- [ ] Per-user and per-IP rate limits everywhere; stricter on auth, registration, password reset
- [ ] Maximum pagination size; GraphQL depth, complexity, and batch-size limits
- [ ] CORS origin allowlist, never reflected; generic prod errors with correlation IDs
- [ ] Restrict HTTP methods per endpoint (405 otherwise); set API security headers
- [ ] GraphQL introspection and field suggestions off in production
- [ ] Debug/test endpoints removed or environment-gated

Lifecycle and business logic:

- [ ] Inventory all endpoints and versions; audit for shadow APIs regularly
- [ ] Deprecate with `Deprecation`/`Sunset` headers; remove after sunset (410)
- [ ] Patch all active versions; staging/sandbox never share production data
- [ ] CAPTCHA/proof-of-work, per-user limits, velocity checks, and device
      fingerprinting/behavioral analysis on sensitive flows

## Detail Files

All in the same `references/` directory as this file.

- `api-security-authorization-examples.md` — full PHP examples for
  API1 BOLA, API3 mass assignment/excessive exposure, API5 function-level auth
  (scoped queries, Symfony voters/groups, Laravel policies/`$fillable`/middleware).
  Open with `muse.read` when implementing or auditing authorization.
- `api-security-auth-resource-business-examples.md` — full PHP
  examples for API2 JWT/API keys, API4 pagination/rate limiting, API6 coupon
  abuse controls. Open with `muse.read` when implementing those controls.
- `api-security-platform-examples.md` — full PHP examples for API7
  SSRF, API8 CORS/errors/methods, API9 version deprecation, API10 third-party
  consumption. Open with `muse.read` for those categories.
- `api-security-graphql-rest-examples.md` — GraphQL introspection,
  depth/complexity, batching, field-suggestion, and DataLoader code, plus REST
  versioning, Content-Type, and HATEOAS examples. Open with `muse.read` when
  configuring a GraphQL or REST API.
- `modern-attacks.md` — comprehensive SSRF (cloud metadata, DNS
  rebinding, redirects, URL validation). Open with `muse.read` for API7 depth.
- `security-headers.md` — comprehensive security-header reference.
  Open with `muse.read` for API8 header details.
