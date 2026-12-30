<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Modern Attack Patterns

Patterns, fixes, and grep leads for SSRF, mass assignment (incl. TYPO3
`__identity` IDOR), race conditions, JSON prototype pollution, and CodeQL
`js/xss-through-dom`. Full PHP/Symfony/Laravel/TYPO3/Doctrine/JS code for
each pattern is in the detail files at the end; this file keeps the facts
needed to spot and judge a finding.

## SSRF

The server fetches an attacker-chosen URL. In cloud deployments this reaches
instance metadata, internal APIs, and private-network resources, leaking IAM
credentials, tokens, and configuration.

Cloud metadata endpoints to test for:

- AWS IMDSv1: `http://169.254.169.254/latest/meta-data/iam/security-credentials/`
- GCP: `http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token`
- Azure: `http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01`
- DigitalOcean: `http://169.254.169.254/metadata/v1/`

AWS IMDSv2 needs a `PUT http://169.254.169.254/latest/api/token` with header
`X-aws-ec2-metadata-token-ttl-seconds: 21600`, then a GET with
`X-aws-ec2-metadata-token: <token>`. It still falls if the SSRF lets the
attacker control HTTP method and headers (e.g. user-supplied cURL options).

**DNS rebinding** defeats validate-then-fetch: the attacker's DNS returns a
public IP at validation, then an internal IP (short TTL) at request time — a
TOCTOU. Fix by resolving once, rejecting internal IPs, and pinning that IP
for the connection (`CURLOPT_RESOLVE` for host:80 and host:443), with
redirects off and a timeout (10s in the example).

**URL-validation bypasses** a blocklist (`localhost`, `127.0.0.1`, `::1`,
`169.254.169.254`) misses: decimal IP (`2130706433` = 127.0.0.1), octal
(`0177.0.0.1`), hex (`0x7f000001`), IPv6 `http://[::1]`, IPv6-mapped
`http://[::ffff:127.0.0.1]`, URL-encoding (`%31%32%37%2e…`), open redirects
to internal targets, attacker DNS resolving internal, userinfo confusion
(`http://expected.com@attacker.com`), and null bytes
(`expected.com%00.attacker.com`).

**Safe fetching is allowlist-based**: https only; explicit allowed hostnames;
reject URL credentials (`user:pass@host`); resolve DNS and reject
private/reserved IPs (`FILTER_VALIDATE_IP` with
`FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE`); no redirects
(`CURLOPT_FOLLOWLOCATION`/`MAXREDIRS` 0, `allow_redirects => false`);
HTTPS-only protocols including redirect protocols; TLS peer/host verification
on; 10s timeout. Framework forms: Symfony wrap the client in
`NoPrivateNetworkHttpClient` (throws `TransportException` on a private
resolved IP); Laravel check host against an allowlist before
`Http::timeout(10)->withOptions(['allow_redirects' => false])`; TYPO3 use
`RequestFactory` only after the same https+host allowlist check. Note the allowlist examples resolve and check DNS but do not pin the result, so combine them with the pinning above where rebinding is in scope.

Grep leads: `file_get_contents($`, `curl_setopt.*CURLOPT_URL`,
`fopen($…https?:`, `new SoapClient($`, `simplexml_load_file($`, `readfile($`,
`copy($…,`, `get_headers($`, `gethostbyname($`.

## Mass Assignment

Binding request input straight to object properties or DB fields lets an
attacker set `is_admin`/`isAdmin`, `role`, or `price`. Vulnerable PHP shapes:
looping input over `property_exists($user, $key)`, and
`array_merge($defaults, $_POST)` overriding safe defaults. Fix: an explicit
field allowlist (e.g. only `name`, `email` copied from input).

- **Laravel**: `protected $guarded = []` makes everything fillable —
  dangerous. Prefer `$fillable = ['name','email','password']` (allowlist);
  `$guarded = ['id','is_admin','role']` (blocklist) is valid but less safe.
  Best: pass only `$request->validate([...])` output to `User::create()`.
- **Symfony**: form types define exactly the accepted fields; fields not
  added (role, isAdmin) cannot be submitted.
- **TYPO3 Extbase**: `__trustedProperties` is an HMAC-signed list of allowed
  field names. Never `allowAllProperties()`; when dynamic mapping is needed,
  `allowProperties('name','email')` and `skipProperties('role','isAdmin','deleted')`.

### TYPO3: the HMAC does not sign the `__identity` value (IDOR)

`__trustedProperties` signs field *names*, not values. A form bound to a
persisted object renders hidden `tx_<plugin>[booking][__identity]` with its
uid; the property mapper loads whatever object that uid names and applies the
allowed properties. Swapping the uid passes the HMAC untouched: trusted
properties decide *which* fields may change, never *whose* object changes.
Check ownership in the writing action against the logged-in frontend user
(`Context` aspect `frontend.user` id; reject 0 or a mismatched owner uid),
and `return` the refusal redirect — since TYPO3 v12 an unreturned
`redirect()` does not stop the action. A check in the *edit* action does not
protect *update*: the attacker submits their own validly signed form with a
different uid.

Grep leads: `protected $guarded = []`, `->allowAllProperties()`,
`array_merge.*$_POST` / `$_REQUEST`, loop-assignment from `$_POST` with
`property_exists`, `extract($`, `->fill($request->all())`, `fromArray($_`.
For the IDOR, list `function (update|delete|save)\w*Action(` and check each
for an ownership check on the mapped object.

## Race Conditions

Timing-dependent behaviour yields duplicate transactions, inventory
overselling, privilege escalation, and file corruption. The core shape is
TOCTOU: check, gap, use (read balance/stock, compare, then write the computed
value — a concurrent request reads the same value).

Fixes by layer:

- **Atomic conditional update**: one statement,
  `UPDATE wallets SET balance = balance - :amount WHERE user_id = :userId AND balance >= :amount`
  in a transaction; `rowCount() === 0` means insufficient funds.
- **Pessimistic locking**: transaction + `SELECT … FOR UPDATE` (Doctrine:
  `LockMode::PESSIMISTIC_WRITE`), then check and update, commit/rollback.
- **Optimistic locking**: `version` column (Doctrine `#[ORM\Version]`);
  update `WHERE id = ? AND version = ?`, retry on mismatch (example: 3
  attempts, 1–10ms jitter).
- **Files**: `file_exists` then `file_put_contents` is TOCTOU; create
  atomically with `fopen($path, 'x')` (O_EXCL, fails if present), or hold
  `flock($fp, LOCK_EX)` across read-transform-write. A file mutex
  (`flock LOCK_EX|LOCK_NB`, poll every 50ms) suits single-server only.
- **Distributed**: Redis `SET lock:<resource> <token> NX PX <ttl>` with a
  random token; release only via a Lua compare-and-delete on that token
  (simplified Redlock).

Grep leads: `file_exists` near `file_put_contents`, SELECT without
`FOR UPDATE` in a write flow, read-then-write pairs (getBalance/updateBalance),
Doctrine find-then-set-then-flush, `unlink($`, `rename($…,$`, `mkdir($`.

## Prototype Pollution via JSON

PHP itself is unaffected, but a PHP API that stores, forwards to Node.js, or
renders JSON into a page without stripping `__proto__`, `constructor`, or
`prototype` keys enables `Object.prototype` pollution in the downstream
JavaScript consumer (e.g. `{"__proto__": {"isAdmin": true}}`).

Defence: recursively remove those three keys, and preferably validate
against an explicit schema/DTO so only expected keys and types survive —
schema validation is the strongest defence. A strict decoder also caps size
(1 MB) and nesting depth (10, anti-DoS), uses `JSON_THROW_ON_ERROR`, and
requires an array/object root. Framework forms: Symfony Serializer into a
DTO with validator constraints (only declared properties map); Laravel
`$request->validate([...])` (only validated keys returned).

Grep leads: `json_decode` on superglobals or `getContent()` without
validation, `echo json_encode($`, `JsonResponse($data)`,
`response()->json($request…`, JSON embedded in `<script>` via `json_encode`.

## CodeQL `js/xss-through-dom` Remediation

The query tracks taint from DOM sources (`element.getAttribute()`,
`querySelector().dataset`) to sinks (`script.src`, `element.innerHTML`),
commonly where `data-*` config values load scripts or set HTML.

A boolean validator does **not** break the taint chain: `if (!isSafeUrl(cfgPath)) return; script.src = cfgPath;`
still alerts, because the original tainted value reaches the sink. The
sanitizer must return a **new constructed value**: parse with
`new URL(url, window.location.origin)`, check `parsed.origin` matches, and
return `parsed.href` (or `null`); assign that. `parsed.href` is a new string
from the URL constructor, which CodeQL recognises as breaking taint.

| DOM source | Sink | Fix |
|---|---|---|
| `el.getAttribute('data-src')` | `script.src` | return `new URL(...).href` |
| `el.dataset.template` | `el.innerHTML` | `textContent` or DOMPurify |
| `el.getAttribute('data-url')` | `window.location` | return `new URL(...).href` + origin check |
| `el.getAttribute('data-path')` | `fetch(...)` | return `new URL(...).pathname` + allowlist |

Grep leads: `getAttribute(...).*.src =`, `…href =`, `…innerHTML =`,
`.dataset..*.src =`, `.dataset..*innerHTML =`.

## Remediation Priority

| Vulnerability | Severity | CVSS | Action | Timeline |
|---|---|---|---|---|
| SSRF to cloud metadata | Critical | 9.0–9.8 | URL allowlist, block metadata IPs | Immediate |
| Mass assignment (admin fields) | High | 7.0–8.5 | fillable/allowlist, audit form handlers | 24 hours |
| Race condition (financial) | High | 7.0–8.0 | DB locking, atomic operations | 24 hours |
| SSRF to internal services | High | 7.0–8.5 | Block private ranges, `NoPrivateNetworkHttpClient` | 48 hours |
| DOM XSS via data attributes | Medium | 4.0–6.5 | Return new sanitized values, not booleans | 1 week |
| Race condition (non-financial) | Medium | 4.0–6.5 | File locking, optimistic concurrency | 1 week |
| JSON prototype pollution | Medium | 4.0–6.0 | Sanitize keys, DTOs/validation | 1 week |
| Mass assignment (non-critical) | Low | 2.0–4.0 | Explicit allowlists | 2 weeks |

## Detail Files

- `~/workspace/custom-skills/netresearch-security-audit/references/modern-attacks-ssrf-examples.md` — full SSRF code: metadata/IMDSv2 chains, DNS-rebinding pinning, bypass list, `SafeUrlFetcher`, Symfony/Laravel/TYPO3 patterns, grep patterns. Open with `muse.read` when implementing or reviewing URL fetching.
- `~/workspace/custom-skills/netresearch-security-audit/references/modern-attacks-mass-assignment-examples.md` — full mass-assignment code: PHP hydration, Laravel fillable/guarded, Symfony forms, TYPO3 trusted properties and the `__identity` IDOR controller, grep patterns. Open with `muse.read` when auditing form/model binding or a TYPO3 update action.
- `~/workspace/custom-skills/netresearch-security-audit/references/modern-attacks-race-condition-examples.md` — full race-condition code: atomic wallet update, `SELECT FOR UPDATE`, optimistic locking, Doctrine locking, atomic file creation/`flock`, file mutex, Redis lock. Open with `muse.read` when fixing a check-then-act flow.
- `~/workspace/custom-skills/netresearch-security-audit/references/modern-attacks-json-dom-xss-examples.md` — full JSON/DOM code: key sanitizer, strict JSON decoder, Symfony DTO and Laravel validation, CodeQL boolean-vs-return-value examples and scenario table. Open with `muse.read` when sanitizing JSON or clearing a `js/xss-through-dom` alert.
