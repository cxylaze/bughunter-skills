# Attack Classes

#### Attack classes — choose and split based on Phase 1

Select classes relevant to the application type; not every class applies to every codebase. Add application-specific classes from Phase 1 and split large codebases per subsystem. Frame work as finding, validating, fixing, and prioritizing vulnerabilities. Validation is source review and bounded local fixtures only — no payload chains, live availability tests, or action in shared environments.

Use `confirmed` only when source evidence and bounded validation establish the full boundary and meaningful result. Use `needs_validation` when a specific deployment, provider, platform, identity, or runtime fact is unavailable; state the missing fact and the safe owner-observed or local check that resolves it.

Companion class files, by target:

- **Native / binary / kernel** (C/C++/Rust-unsafe, kernel modules, parsers/decoders, FFI, concurrent runtimes, loaders, JITs, firmware): [MEMORY-SAFETY-AND-BINARY.md](MEMORY-SAFETY-AND-BINARY.md).
- **AI / LLM / agent** (chatbots, RAG, persistent memory, tool-calling, MCP, prompt assembly, model-controlled actions): [AI-AND-LLM.md](AI-AND-LLM.md).
- **HTTP, web, and identity** (web apps, APIs, reverse proxies, CDNs, gateways, custom HTTP parsers, sessions, CSRF, JWT, OAuth/OIDC, SAML, MFA, passkeys, account recovery/linking, API keys, mTLS): [WEB-PROTOCOL-AND-AUTH.md](WEB-PROTOCOL-AND-AUTH.md).
- **Client-side and browser** (SPAs, browser extensions, embedded webviews, service workers, browser storage, cross-window messaging, CORS, WebSockets, DOM rendering): [CLIENT-SIDE.md](CLIENT-SIDE.md).
- **Supply-chain and release** (dependency resolution, generated inputs, CI, release/signing/promotion, updates, plugins, extensions): [SUPPLY-CHAIN-AND-RELEASE.md](SUPPLY-CHAIN-AND-RELEASE.md).
- **Cloud and deployment** (IAM, infrastructure as code, containers/Kubernetes, service mesh, serverless/edge, ingress, provider events, runtime configuration): [CLOUD-AND-DEPLOYMENT.md](CLOUD-AND-DEPLOYMENT.md).
- **Protocol, RPC, and messaging** (gRPC, GraphQL transports, Protobuf/Cap'n Proto/Thrift, custom protocols, queues, brokers, pub/sub, webhooks, streaming RPC): [PROTOCOLS-RPC-AND-MESSAGING.md](PROTOCOLS-RPC-AND-MESSAGING.md).
- **Resource-exhaustion and availability** (untrusted work consuming shared CPU/memory/disk/connections/workers/queues/quotas/operator spend): [RESOURCE-EXHAUSTION-AND-AVAILABILITY.md](RESOURCE-EXHAUSTION-AND-AVAILABILITY.md).
- **Data-isolation and lifecycle** (multi-tenant stores, caches/search, object links, analytics, export/backup, migration, deletion, retention, restore): [DATA-ISOLATION-AND-LIFECYCLE.md](DATA-ISOLATION-AND-LIFECYCLE.md).
- **Desktop, mobile, and local-IPC** (native apps, deep links, webview bridges, exported components, privileged helpers, local daemons, Unix sockets/XPC/Binder/D-Bus): [DESKTOP-MOBILE-AND-LOCAL-IPC.md](DESKTOP-MOBILE-AND-LOCAL-IPC.md).

**Injection** (subagent_type: `general`)
Trace untrusted input from entry point to dangerous sink. What counts as a "dangerous sink" depends on the application:
- Web apps: SQL queries, HTML output, shell commands, template engines, file paths, HTTP redirects, deserialization
- Libraries: any function that processes caller-supplied data without validation — buffer operations, parsers, format strings
- CLI tools: shell command construction, file path handling, environment variable interpolation
- Services: query construction, message serialization, log injection, LDAP/XPATH queries
- Client-side (browser/JS): DOM XSS, prototype pollution, `postMessage`/origin trust, and other browser-side classes — covered by the [CLIENT-SIDE.md](CLIENT-SIDE.md) companion blocks when selected

Do not stop at direct paths: look for indirect injection (data stored safely, then used in a dangerous context by different code), injection through field names, keys, headers, and metadata — not just values — and into secondary systems (logs, caches, search indexes, analytics).

**Access control** (subagent_type: `general`)
Verify a caller cannot act outside its authority: not just that permission checks exist, but that they check the *right* permission for the *right* resource via the *right* mechanism:
- Is there a path to the same state change that checks a different (weaker) permission?
- Can a field in the request body override what the permission system intended to restrict?
- Are there endpoints that gate on authentication but forget authorization?
- Does the same resource have multiple access paths with inconsistent checks?
- What about bulk/batch/export/import operations — do they enforce per-item permissions?

For complex access models, split into separate agents for auth bypass vs authorization logic.

**Resource and file handling** (subagent_type: `general`)
- Path traversal (reading/writing outside intended directories) — including through symlinks, encoded sequences, and null bytes
- SSRF (making the application fetch attacker-controlled URLs) — including through redirects, DNS rebinding, and URL parser differentials
- Unsafe deserialization, archive extraction (zip slip), temp file handling
- Memory safety (if applicable): buffer overflows, use-after-free, integer overflow
- Race conditions on file operations (TOCTOU between check and use)

**Cryptography and secrets** (subagent_type: `general`)
- Weak randomness for security-critical values (tokens, keys, nonces)
- Hardcoded secrets, secrets in logs, error messages, URLs, or client-visible responses
- Broken key derivation, missing HMAC verification, nonce reuse
- Timing side-channels on secret comparison
- Misuse of crypto primitives (ECB mode, unauthenticated encryption, static IVs, etc.)
- What happens when crypto operations fail? Does the error path fall back to no-crypto?

**Business logic** (subagent_type: `general`)
Hunt logic errors by hand — scanners cannot find them, and they yield high-impact findings. For each major workflow:
- **State machine violations**: Can you skip steps? Go backwards? Reach an invalid state? What happens if you replay a completed flow? What about partial failure — if step 2 of 3 fails, is step 1 rolled back?
- **Race conditions with business impact**: Concurrent operations that produce invalid states (double-spend, double-approve, lost updates). Focus on operations that check-then-act non-atomically.
- **Numeric/quantity manipulation**: Negative values, zero values, overflow, precision loss, type coercion between string and number.
- **Access boundary violations**: Not "does the permission check exist" but "is it the right check for the business rule?" Can input to one operation bypass a restriction enforced on a different operation for the same effect?
- **Implicit trust assumptions**: Data from storage, config, other components, or plugins assumed safe because "we validated it on the way in." What if a different code path wrote it?
- **Time-based logic**: Expiry checks, scheduling, rate windows, clock skew. What happens at exact boundary moments? What about timezone differences between components?
- **Plan and entitlement**: Does each paid feature, add-on, and count limit read the current server-side entitlement at the gate, with one atomic check for a count? Do a downgrade, cancellation, seat transfer, or failed payment end every copy of the grant?
- **Default and fallback behavior**: What is the security posture when config is missing? When a feature flag is off? When a dependency is unavailable? When the system is mid-migration?

**Feature abuse and data leakage** (subagent_type: `general`)
Legitimate features used for unintended purposes. Look for bugs in the design, not only in the code:
- **Export/backup as exfiltration**: Can a low-privilege user trigger an export, snapshot, or backup that includes data above their access level? Can they export other users' data? Does the export include deleted/draft/private content? Revision history that was supposed to be pruned?
- **Import/restore as injection**: Can import overwrite existing data? Can it create records that bypass normal validation? Can it inject content into collections the user has no write access to? Does it respect the same permission model as the UI?
- **Search/filter/sort as oracle**: Can search queries reveal whether content exists that the user cannot directly access? Do filter parameters let users probe statuses, roles, or fields they should not know about? Does sorting by a hidden field reveal its values through result ordering?
- **Enumeration through side effects**: Do error messages differ between "does not exist" and "no access"? Do response times differ? Response sizes? HTTP status codes? Can you enumerate users through password reset, invite, or registration flows?
- **Preview/draft/staging leakage**: Are preview tokens scoped to one item or do they unlock broader access? Can draft content be discovered through search, RSS feeds, sitemaps, or API listing endpoints? Can cache headers cause a CDN to serve private content publicly?
- **Notification/webhook as SSRF**: Can a user set a notification URL, webhook URL, or callback URL that the server fetches? Is it validated against internal networks? What about after a redirect?

**Chained vulnerabilities and trust boundaries** (subagent_type: `general`)
Allowed or contained behavior becomes a vulnerability when another component or lifecycle step relies on a stronger guarantee:
- **Multi-step boundary failures**: Map what a low-privilege principal may read, write, invoke, and retain, then connect only concrete outputs to later trust decisions. Confirm each prerequisite and do not assume a downstream effect.
- **Cross-component trust gaps**: Component A validates input and passes it to component B. Compare the exact guarantee A produces with what B assumes, including truncation, type coercion, normalization, tenant scope, and plugin/extension access.
- **Second-order use**: Data safe when stored may become dangerous in a later context. A field name becomes a JSON path, a slug becomes a file path, escaped text enters raw rendering, or a stored string becomes a URL, regex, template, or policy expression.
- **Scope and capability growth**: Token, API-key, plugin, OAuth, MCP, or AI capabilities become broader after delegation, refresh, caching, role change, or composition. Name the concrete operation the resulting principal should not have.
- **Timing and ordering**: Review setup, migration, soft-delete, revoke/cache expiry, check/use, and validate/consume windows. Confirm stale state is accepted before reporting.
- **Rollback and recovery**: Undelete, restore, revision rollback, and cancellation must apply current ownership, validation, and authorization. Confirm which invalid state is restored.
- **Values that a trusted hop sets**: For each header, metadata field, context value, claim, or source address that the code treats as set by a trusted component, find the component that sets it and the paths on which it does not. Can the client, tenant code, an upstream response, a loop back through the system, or a rewrite set it first? Network location is not authentication.

**Absent and uneven controls** (subagent_type: `general`)
The other classes start from code that is present: a sink, a check, a primitive. This class starts from a control that must be present and is not, or that one path applies and another does not — no line looks wrong, so a reader can read the whole file and report nothing. Before reading an implementation, write down the controls the entry point or option must have, then find the line that applies each:
- **Sibling comparison**: List the handlers, methods, message types, or wrappers that do the same kind of work. Compare the checks of each: authentication, authorization, validation, sanitizing or wrapping, size limit, attempt limit. Does one sibling have fewer checks than the others? Was a method or a type added after the control was written and never brought under it?
- **One option, every path**: For each option that exists for security (proxy, name resolution, TLS settings, host allow-list, redirect limit, timeout, strict or sandbox mode), list every transport, protocol version, redirect, retry, fallback, and fast path. Does the option reach each one? Does it survive a copy, merge, clone, or serialization of the options object, including the values that a serializer drops (functions, class instances, unknown keys)?
- **Every path to the same effect**: List every way to reach a protected effect: each hostname and alias, default platform name, preview or version URL, port, protocol, API version, rewrite target, internal call, and direct origin. Does each path pass the same authentication, policy, and limits, evaluated on the request that the code finally receives?
- **State that outlives its request**: Module variables, singletons, caches, pooled connections with their session settings, async context, warm workers. Can the identity, headers, or tenant data of one request stay there and reach the next? Identity set for one request must be cleared on every exit, including errors. A handler that runs without a request (timer, scheduled job, queue consumer, socket event): where does it get its principal?
- **Limits on work before authentication**: What bounds the failed attempts at a login, token, code, or reset check? What bounds the size of a body, message, or frame, the number of items, and the nesting depth before the caller is known? State the secret or the resource that the absent bound protects.
- **Values from the peer against local state**: Identifiers, indexes, lengths, sequence numbers, and state names that the other side sends. Is each one checked against what this side created, owns, or expects in its current state? A client that reads from a server needs these checks as much as a server that reads from a client.
- **Names that reach an interpreter**: A sort column, field name, table, operator, direction, header name, or format that the request chooses. Value escaping does not protect a name. Is the name checked against the set of registered names before it goes into a query, path, template, or command?
- **Setup and first-run paths**: Does an installer, first-user, or bootstrap endpoint decide "not set up yet" and then act in a separate step? Can two requests both pass the decision? Is the endpoint closed after setup on every route that reaches it?
- **Helpers written for trusted input**: A parser, expander, loader, or merge function made for operator input (command line, local configuration, environment) often has convenience features: expansion from the process environment, file inclusion, interpolation, wildcard match. Is the same helper called on data from a package, image, manifest, repository, request, or peer? Name the convenience feature that the untrusted side then controls.
- **Authority given to a callee**: What does a child process, plugin, hook, template, or sandboxed code get from its parent: environment, open descriptors, credentials, working directory, globals? Compare what it gets with what it needs.
- **Check and use on the same form**: Is a value compared, matched, or validated in one form (raw, encoded, mixed case, not normalized) and used in another? Does the output of the serializer parse back to the same structure? Cite both lines: the check, and the later decode, normalize, resolve, or serialize step. When two components decide on the same bytes (an inspector and a parser, a signer and a resolver, a policy matcher and a router, a cache and an application), do they agree on duplicates, encodings, case, Unicode form, delimiters, and empty or trailing parts? Content above an inspection limit, or content that does not parse, must be blocked, not passed.
- **Indirect reach of a filtered property**: A filter or sanitizer examines one element, key, or node at a time. Can another element set, target, alias, or reference the filtered property (animation or binding targets, references, includes, prototypes, redirects)?
- **Failure paths**: When a check raises an error, times out, gets an absent or empty value, or loses its backing store (cache, database, remote service), does the code deny? Find each `catch`, default value, and early return on a security decision, and what the caller gets.

An absent control is a finding only with a concrete boundary: name the caller who reaches the path, the control that is absent, the sibling or path that has it when one exists, and the result. Do not report an absent second layer when a control at a cited line gives the same guarantee.

**More to check** (subagent_type: `general`)
Detailed per-surface checks (required property plus `Signals:` grep terms) live in the detail files below; copy the matching blocks into the assignment:
- `More to check: Authentication and identity`, `More to check: Authorization and isolation of data`, `More to check: Business rules and abuse of value`, `More to check: Cryptography, secrets, and certificates` — [MORE-TO-CHECK-AUTH-BUSINESS-CRYPTO.md](MORE-TO-CHECK-AUTH-BUSINESS-CRYPTO.md)
- `More to check: Files, parsers, and serialization`, `More to check: Interpreters and injection`, `More to check: Outbound requests between services` — [MORE-TO-CHECK-FILES-INJECTION-OUTBOUND.md](MORE-TO-CHECK-FILES-INJECTION-OUTBOUND.md)
- `More to check: Deployment and exposed services`, `More to check: Exposure of data`, `More to check: Firmware and devices`, `More to check: Protocols and messaging`, `More to check: Sandboxes and untrusted code`, `More to check: Smart contracts and consensus` — [MORE-TO-CHECK-DEPLOYMENT-PROTOCOLS-CONTRACTS.md](MORE-TO-CHECK-DEPLOYMENT-PROTOCOLS-CONTRACTS.md)

**Wildcard** (subagent_type: `general`)
No category: find vulnerabilities outside the assigned classes, in boring/disconnected code and incomplete, experimental, compatibility, and fallback features, under the same boundary and validation requirements. Full starting points are in [WILDCARD-AND-OBVIOUS.md](WILDCARD-AND-OBVIOUS.md); copy that block into the assignment.

**Obvious things** (subagent_type: `general`)
The literal basic-exposure checklist others assume someone checked (secrets, debug gating, seed credentials, unprotected endpoints, committed secret files, dependencies/CVEs, dynamic execution, CORS, cookies, redirects, TLS, verbose errors) is in [WILDCARD-AND-OBVIOUS.md](WILDCARD-AND-OBVIOUS.md); copy that block into the assignment. A flag is not a finding — verify the full code path before reporting.

## Detail Files

- `~/workspace/custom-skills/cloudflare-security-audit/MORE-TO-CHECK-AUTH-BUSINESS-CRYPTO.md` — `More to check` blocks: authentication and identity, authorization and isolation of data, business rules and abuse of value, cryptography/secrets/certificates. Open with `muse.read` when identity, authorization, payments/entitlements, or cryptography is in scope.
- `~/workspace/custom-skills/cloudflare-security-audit/MORE-TO-CHECK-FILES-INJECTION-OUTBOUND.md` — `More to check` blocks: files/parsers/serialization, interpreters and injection, outbound requests between services. Open with `muse.read` when the target parses files or formats, builds queries/commands/templates, or makes outbound requests.
- `~/workspace/custom-skills/cloudflare-security-audit/MORE-TO-CHECK-DEPLOYMENT-PROTOCOLS-CONTRACTS.md` — `More to check` blocks: deployment and exposed services, exposure of data, firmware and devices, protocols and messaging, sandboxes and untrusted code, smart contracts and consensus. Open with `muse.read` when the target ships builds/routes, exposes diagnostics, runs on devices, speaks TLS, sandboxes code, or includes contracts.
- `~/workspace/custom-skills/cloudflare-security-audit/WILDCARD-AND-OBVIOUS.md` — full Wildcard starting points and the literal Obvious things checklist, including the verify-the-full-code-path rule. Open with `muse.read` when assigning either class.
