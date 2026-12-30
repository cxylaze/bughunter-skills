<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Frontend / Client-Side Security Reference

Client-side JavaScript runs in an untrusted environment: attackers can
manipulate the DOM, intercept messages, and abuse browser APIs. This
reference gives the audit criteria and detection patterns for each frontend
vulnerability class; vulnerable/secure code examples and server configs are
in the detail files at the end.

Relevant standards: OWASP A03:2021 (Injection), A05:2021 (Security
Misconfiguration), A07:2021 (Identification and Authentication Failures),
A04:2021 (Insecure Design), CWE-79 (XSS), CWE-346 (Origin Validation
Error), CWE-598 (Use of GET Request Method With Sensitive Query Strings),
CWE-922 (Insecure Storage of Sensitive Information).

---

## 1. DOM-Based XSS

Untrusted data from a **source** flows into a dangerous **sink** without
sanitization, entirely in the browser; unlike reflected/stored XSS the
payload never reaches the server.

**Sinks** (critical unless noted): `element.innerHTML`, `element.outerHTML`,
`document.write()`/`writeln()`, `eval()`, `setTimeout(string, ms)` and
`setInterval(string, ms)` (implicit `eval`), `Function(string)`,
`jQuery.html()` (delegates to `innerHTML`), `element.insertAdjacentHTML()`;
high: `jQuery.append()`/`prepend()` (parse HTML strings),
`location.href = ...`, `location.assign()`/`replace()` (`javascript:` URLs).
Audit jQuery `.after()` too.

**Sources**: full attacker control — `location.hash`, `location.search`,
`location.href`, `document.URL`, `window.name` (set by opener, persists
across navigations), `postMessage` data (any origin unless validated);
partial — `document.referrer`, `document.cookie` (subdomain/XSS injection);
conditional — Web Storage (compromised if prior XSS).

**Tracing**: (1) find all reads of `location.*`, `document.referrer`,
`window.name`, `postMessage` handlers; (2) follow each value through
assignments, parameters, return values; (3) check sanitization matches the
context (HTML entity encoding for HTML sinks, JS escaping for JS sinks);
(4) flag any sink reached; (5) confirm with a proof-of-concept URL/message.

**Fixes**: `textContent`/`setAttribute` and DOM APIs (`createElement`)
instead of HTML sinks; jQuery `.text()` instead of `.html()`; function
references, never strings, to timers; DOMPurify only where HTML rendering
is required; CSP with `script-src` restrictions and nonces.

A URL that passed a scheme allowlist is still not safe to interpolate into a
quoted HTML attribute. The WHATWG parser keeps `"`, `'` and backtick
unescaped in the host: `new URL('https://x"onmouseover=alert(1)//').href`
returns the quote unchanged (Node 26.13, Chromium 143), so
`` `<a href="${url.href}">` `` breaks out of the attribute and adds a
handler. Assign the property (`link.href = url.href`) instead of building
markup, or attribute-escape `& " ' < >`.

**Detection** — run as `grep -rnP` (PCRE) so `\s` and character classes
behave; POSIX-ERE grep needs `[[:space:]]` in place of `\s`:

```bash
grep -rnP '\.innerHTML\s*=' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP '\.outerHTML\s*=' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP 'document\.write(ln)?\s*\(' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP '\beval\s*\(' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP 'setTimeout\s*\(\s*['\''"`]' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP 'setInterval\s*\(\s*['\''"`]' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP 'new\s+Function\s*\(' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP '\.insertAdjacentHTML\s*\(' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP '\$\(.*\)\.(html|append)\s*\(' --include='*.js' --include='*.ts' .
```

## 2. Subresource Integrity (SRI)

SRI lets the browser verify a fetched script/stylesheet was not tampered
with; without it a compromised CDN injects code into every loading site.
Use it **always** for third-party CDN resources, **recommended** for any
domain not fully controlled, **optional** same-origin. Algorithms
`sha256`/`sha384`/`sha512`, default `sha384`; multiple hashes allowed.
Cross-origin SRI requires the `crossorigin` attribute — without it the
browser does not validate and fails silently or with a CORS error.
Automate hash generation in the build pipeline and monitor CSP reports for
mismatches. Hash commands and tag examples: `frontend-security-examples.md`.

**Detection**: external `<script src="https://...">` / `<link href="https://...">`
tags without an `integrity` attribute:

```
<script[^>]+src=["']https?://[^"']+["'][^>]*>  (without 'integrity' in the tag)
<link[^>]+href=["']https?://[^"']+["'][^>]*>   (without 'integrity' in the tag)
```

## 3. postMessage Security

Two classes: **receiving** untrusted messages (missing origin validation)
and **sending** to untrusted origins (wildcard `targetOrigin` — if the child
iframe navigates away, the secret goes to the attacker). Structured clone
can also deliver unexpected types (`Blob`, `ArrayBuffer`, `File`,
`MessagePort`); a handler assuming a string invites type confusion,
especially if the value reaches a sink.

**Fixes**: validate `event.origin` against an explicit allowlist in every
`message` handler; validate `event.data` type/shape before processing; use
safe sinks; send with an explicit `targetOrigin`, never `'*'` for sensitive
data; prefer `MessageChannel` for trusted bidirectional communication.

**Detection**:

```
addEventListener\s*\(\s*['"]message['"]   (then check for event.origin validation)
\.postMessage\s*\([^)]*,\s*['"\*]         (wildcard targetOrigin; misses a first argument containing `)`)
```

## 4. Client-Side Storage Security

`localStorage`/`sessionStorage` are readable by any JavaScript on the
origin; one XSS grants full read/write. Never store: authentication tokens
(JWT, API keys — critical, no `httpOnly` protection), session IDs
(critical, hijacking), passwords/secrets (critical, plaintext), PII (high,
persists after tab close), CSRF tokens (high, defeats their purpose),
financial data (high, PCI-DSS).

**Fixes**: `httpOnly; Secure; SameSite=Strict` cookies set by the server,
`credentials: 'include'` on fetch, server-side sessions for sensitive
state. Non-sensitive preferences (theme, language, sidebar state) are
acceptable. Clear both storages on logout.

**Detection**:

```
localStorage\.setItem\s*\(\s*['"][^'"]*(?:token|secret|password|key|session|jwt|auth|ssn|credit)[^'"]*['"]
sessionStorage\.setItem\s*\(\s*['"][^'"]*(?:token|secret|password|key|session|jwt|auth|ssn|credit)[^'"]*['"]
```

## 5. CORS Misconfiguration

CORS relaxes the Same-Origin Policy; misconfiguration lets attackers read
authenticated responses from a victim's browser.

- **Origin reflection** (echoing the request `Origin` in
  `Access-Control-Allow-Origin`) allows every origin; with
  `Access-Control-Allow-Credentials: true` it is the most common exploitable
  misconfiguration.
- **Wildcard + credentials** (`Allow-Origin: *` with credentials) is
  forbidden by the spec and browsers block it, but custom middleware may
  not enforce this.
- **Null origin** in the allowlist is exploitable: sandboxed iframes and
  `data:` URLs send `Origin: null`.

**Fixes**: strict origin allowlist; credentials/methods/headers only as
needed and only for allowlisted origins; `Vary: Origin` whenever CORS
headers are dynamic (cache poisoning); `Access-Control-Max-Age` to cut
preflight volume; answer preflights with CORS headers only for allowlisted
origins. PHP/nginx/Apache vulnerable and secure configs:
`frontend-security-server-configs.md`.

**Detection**:

```
Access-Control-Allow-Origin.*\$.*origin          (reflection, unvalidated)
Access-Control-Allow-Origin.*\$_SERVER\['HTTP_ORIGIN'\]
Access-Control-Allow-Origin.*\$http_origin
Access-Control-Allow-Origin.*\*                  (with Allow-Credentials: true)
Access-Control-Allow-Origin.*null
```

## 6. JavaScript Dependency Security

Third-party dependencies are a large attack surface: one compromised
package can exfiltrate data from every installing application. Audit with
`npm audit` (`--production`, `fix`, `fix --force` only with review),
`yarn audit` / `yarn npm audit`, `pnpm audit`; fail CI on high/critical.
Tools: Snyk (scanning, fix PRs, licenses), Socket.dev (typosquatting,
install scripts, obfuscated code, network access), Renovate/Dependabot
(update PRs), `npm-audit-resolver` (tracked exceptions).

Lock files (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`) pin exact
versions and integrity hashes: commit them, review their diffs in PRs, use
lock-file-strict installs in CI (`npm ci`, `yarn install --frozen-lockfile`
/ `--immutable`) — never plain `npm install`/`yarn install`, which can
resolve unexpected versions — and enable `ignore-scripts` in `.npmrc` for
untrusted packages. Audit commands and CI examples:
`frontend-security-server-configs.md`.

**Detection**: missing lock file; `.npmrc` without `ignore-scripts=true`;
CI running plain installs:

```
npm install(?!\s+--package-lock-only)
yarn install(?!\s+--frozen-lockfile|--immutable)
```

## 7. Dynamic Code Execution

The §1 code-execution sinks (`eval`, `new Function`, string timers,
`document.write`) are injection points wherever input reaches them,
including template-literal construction:
`eval('`Hello, ${name}!`')` or `new Function('data', 'return `' + tpl + '`')`
runs attacker `${...}` expressions in page context.

**Fixes**: ban via ESLint (`no-eval`, `no-new-func`, `no-implied-eval`);
CSP `script-src` without `'unsafe-eval'`; safe math parsers (mathjs,
expr-eval) instead of `eval`; operation allowlists instead of dynamic
dispatch; function references to timers.

**Detection**: §1 patterns, plus a variable (possibly a string) passed to
`setTimeout`: `setTimeout\s*\(\s*[^()\s,]+\s*,`

## 8. Client-Side Open Redirects

A trusted domain redirecting to an attacker site enables phishing and OAuth
token theft. Sinks: `location.href`/`assign()`/`replace()` and meta refresh
fed from URL parameters (`?redirect=https://evil.com`, also
`javascript:alert(...)`). String validation fails: `startsWith('/')` passes
`//evil.com`; `includes('example.com')` passes `evil.com/example.com` and
`example.com.evil.com`.

**Fixes**: parse with `new URL(userUrl, window.location.origin)`, allow
only `http:`/`https:`, validate `parsed.origin` against an allowlist (or
require same-origin for relative-only redirects — the protocol check is
still needed, since `blob:https://app.example.com/<id>` carries the page's
origin), fall back to `'/'`, and return the parsed `href`, never a path:
`/.//evil.com` has the path `//evil.com`, and the browser parses the
returned string again. Log and alert on blocked attempts.

**Parser normalization**: the URL parser rewrites input before an origin
exists — it removes tab, LF and CR anywhere, treats `\` like `/` in http(s)
URLs, and resolves dot segments. A string-level check (collapsing `//`,
testing a leading `/`) is evaluated against one URL while the browser
navigates to another. Parse, compare origin, hand on the parsed `href`. If
a string sanitizer cannot be avoided, strip control characters and
backslashes first, collapse slash runs second, then parse and assert the
same origin.

Keep a payload table as regression tests next to the sanitizer, asserting
scheme and origin of the returned value re-parsed against the page URL (a
`blob:` URL of the page's own origin passes an origin-only assertion). The
secure examples in `frontend-security-examples.md` return a same-origin
http(s) URL for every row (measured Node 26.13 and Chromium 143; `blob:`
row Node 26.13
only); an earlier `pathname + search + hash` version returned
`//evil.example` for the dot-segment rows:

| Payload | Exercises |
|---|---|
| `javascript:alert(1)`, `data:text/html,...` | scheme allowlist |
| `blob:https://app.example.com/<id>` | non-HTTP scheme with page origin |
| `//evil.example`, `https://evil.example` | protocol-relative / absolute |
| `/\evil.example`, `\\evil.example` | backslash read as slash |
| raw tab/LF/CR between slashes (`%09`/`%0A`/`%0D` in a query, decoded) | removed control characters |
| `/.//evil.example`, `/%2e//evil.example` | dot segments leaving path `//` |
| `https://app.example.com@evil.example` | userinfo before the real host |

**Detection**:

```
location\.href\s*=\s*.*(?:URLSearchParams|location\.search|location\.hash|getParameter)
location\.(assign|replace)\s*\(.*(?:URLSearchParams|location\.search|location\.hash)
window\.open\s*\(.*(?:URLSearchParams|location\.search|location\.hash)
```

## 9. Password Forms Submitted as GET

A `<form>` without `method` uses `method="get"`: a native submit navigates
to the `action` (current URL if absent) with every named field in the query
string. A form relying on a JavaScript submit handler is submitted natively
when JavaScript is disabled/blocked/fails to load, or the user presses
Enter before the handler is registered (slow network, large bundle,
pre-hydration). Passwords then land in browser history, reverse-proxy and
web-server access logs, and — under the default referrer policy — the
`Referer` of same-origin requests from the next page. CWE-598, OWASP
A04:2021.

Real case: netresearch/ldap-selfservice-password-changer had no `method` on
its change-, reset- and forgot-password forms; with JavaScript off, Enter
navigated to `/?username=…&current_password=…&new_password=…&confirm_password=…`
and `/reset-password?new_password=…&confirm_password=…` (forgot-password
leaked only username/e-mail). Fixed in
[lufox-digital/ldap-selfservice-password-changer#741](https://github.com/lufox-digital/ldap-selfservice-password-changer/pull/741).

**Fixes**: `method="post"` on every form containing a password field, and
no submit button with a `formmethod` other than `post` — `formmethod="get"`
overrides the form, and an invalid value (`formmethod="pot"`) also means
GET; check every button's `formmethod`/`formaction` (Enter submits only
through the first). `method="post"` alone is a complete fix only when the
`action` endpoint accepts a form-encoded POST. When it accepts only JSON
from the script, a native POST still goes to the page URL and fails or is
ignored with no result shown, so the form must also stay unusable until the
handler exists: render the submit button `disabled` (with
`autocomplete="off"`, or Firefox restores the enabled state on reload),
enable it in the code that registers the handler, show a `<noscript>`
notice, and serve the script under a versioned URL so a cached older script
cannot run against a newer template shipping the disabled button.

**Detection**: in server templates (`.html`, `.htm`, `.twig`, `.tmpl`,
`.gohtml`, `.tpl`, `.php`, `.erb`, `.hbs`, `.j2`, `.jinja`, `.njk`,
`.cshtml`), a `<form>` without `method="post"` whose body mentions
"password". Matching `type="password"` misses real cases: the tag spans
lines, and the input is often a partial/component (in the real case the
template held `{{ template "input" InputOpts "current_password" …
"password" … }}` and the partial rendered `type="{{ .Type }}"`, so
`type="password"` existed in no source file). Match the whole file as one
record (PCRE, case-insensitive):

```
<form\b(?!(?:<[?%][\s\S]*?[?%]>|[^>])*?\smethod\s*=\s*["']?post(?![\w-]))(?:<[?%][\s\S]*?[?%]>|[^>])*>(?:(?!</form)[\s\S])*?password
```

```bash
# GNU grep: -z reads each file as one record, so the pattern spans lines
grep -rlzPi --include='*.html' --include='*.htm' --include='*.twig' \
  --include='*.tmpl' --include='*.gohtml' --include='*.tpl' --include='*.php' \
  --include='*.erb' --include='*.hbs' --include='*.j2' --include='*.jinja' \
  --include='*.njk' --include='*.cshtml' \
  --exclude-dir=.git --exclude-dir=node_modules --exclude-dir=vendor \
  '<form\b(?!(?:<[?%][\s\S]*?[?%]>|[^>])*?\smethod\s*=\s*["\x27]?post(?![\w-]))(?:<[?%][\s\S]*?[?%]>|[^>])*>(?:(?!</form)[\s\S])*?password' .
```

The pattern is a regex over template source, not an HTML parser: a `>`
inside a quoted attribute, `</form` in a comment, or server code in the tag
can cause misses or false hits — confirm each hit, and check rendered HTML
where the template is unusual. It reports forms whose label/help mentions
"password" (a forgot-password form, which still leaks username/e-mail),
template-expression methods (`method="{{ m }}"`) and `method="dialog"` —
confirm the rendered value. It misses framework-rendered tags (TYPO3 Fluid
`<f:form>`, Symfony `form_start()`). Component markup (JSX, Vue, Svelte) is
excluded, but such a form can still exist before its handler is registered
(script renders first, binds later) and a server-rendered one (Next.js,
Nuxt, SvelteKit) can be submitted before hydration — check those in the
rendered HTML and in creation/handler order.

**Verification**: (1) JavaScript disabled (browser settings, or Chromium
`--blink-settings=scriptEnabled=false`), synthetic values, Enter in the
last field; (2) address bar and server/proxy log must show no field values
— after the fix, no navigation (button disabled) or a POST; the address bar
may show the `action` URL, never values; (3) JavaScript on, throttled
network, Enter before the script loads — same result; (4) Firefox, reload
with scripts blocked, submit button still disabled.

## Detail Files

- `~/workspace/custom-skills/netresearch-security-audit/references/frontend-security-examples.md`
  — vulnerable/secure code for DOM XSS, SRI (hash commands, tags),
  postMessage, client storage, dynamic code execution, open redirects
  (`safeRedirect`/`safeRelativeRedirect`), and password GET forms. Open
  with `muse.read` when writing a finding or a fix.
- `~/workspace/custom-skills/netresearch-security-audit/references/frontend-security-server-configs.md`
  — CORS vulnerable/secure PHP, nginx and Apache configs, null-origin
  exploit, dependency audit commands and GitHub Actions/GitLab CI examples.
  Open with `muse.read` when auditing server config or CI.
