# Phase 2 detail — phase-02-eligibility-and-matrix.md

Mechanical objective, eligibility/evidence contracts, and the full class matrix with stages and modes.

Detail for `phase-02-sweep.md`, subordinate to the local safety override in `../SKILL.md` and standing user/system rules. Where anything here conflicts with that override, the override wins.

---

## The objective, stated mechanically

Not "find N bugs". The phase is done when every class applicable to this access mode has been worked across every shape eligible for that class.

```bash
# `pending` is an upper bound, not the work list. It includes static assets and
# shapes with no input or state relevant to a given class.
mkdir -p "$R/eligibility"
for t in "${TESTS[@]}"; do
  $EP pending --test "$t" 2>/dev/null | sort -u > "$R/eligibility/$t-pending-all.txt"
done
```

Before dispatching a class, build `$R/eligibility/<class>-eligible.txt` from union below, then filter to canonical `scope-hosts.txt` hosts and required sink or state:

```text
endpoint catalog and browser-observed traffic
+ authenticated and unauthenticated mitm traffic
+ API documents and GraphQL operations
+ JS and source-map operation candidates
+ SPA route-manifest candidates
= candidate union before class filtering
```

`$EP pending --test <class>` is only one source. A candidate does not disappear because browser walk failed to trigger it. Examples: SSRF needs attacker-controlled URL-like input; upload needs file input or processing route; IDOR needs object reference; numeric tampering needs numeric state; session and OAuth need auth-flow routes; DOM XSS needs browser-rendered input. Static assets, health checks, unrelated GET routes, and third-party provider traffic are not eligible for every class.

Create an eligibility file and `$R/eligibility/<class>-reason.txt` for every class. For non-empty eligibility, reason file states exact sink/state rule used to include shapes. For empty eligibility, it states why class is mode-inapplicable or why target has no matching sink/state. Add same rationale to relevant angle file when one exists. Do not write `hunt/RECON-NOTES.md`; close-out owns that file. Missing eligibility or reason means class was never routed, not that it had zero work.

Every operation candidate whose `classes` array contains `<class>` must appear in that class's eligibility file. This rule is mechanical. Do not filter it out because request was static-only, browser never fired it, current identity lacks object state, or prerequisite is blocked. Those conditions produce a `partial` event for exact shape. Coverage helper rejects an empty or incomplete eligibility file when matching candidates exist.

Only a schema-valid entry in `raw/orphan-exclusions.jsonl` can exempt a candidate from eligibility. Allowed categories are exact duplicate/alias covered by another eligible or tested shape, explicit program-policy exclusion, third-party/out-of-scope host, or proven parser artifact. Each requires file-backed evidence. Static-only state, no live request, missing identity/context/object, or blocked prerequisite is never an exclusion. Phase 03 documents full schema and closeout helper enforces it.

The remaining work list for a class is intersection of pending and eligible:

```bash
comm -12 "$R/eligibility/$t-pending-all.txt" \
  <(sort -u "$R/eligibility/$t-eligible.txt") \
  > "$R/eligibility/$t-remaining.txt"
```

This keeps coverage measurable without generating `38 × every discovered URL` synthetic skip events. A genuinely eligible shape that cannot be exercised gets `partial` with exact prerequisite or challenge gap. Use `skipped` only for explicit policy exclusion, and name exclusion source in note.

Before working the list by hand, let the CLI close the cheap gaps for you:

```bash
$EP coverage-fill    # single OPTIONS + GET per shape missing methods_allowed or per-identity status
```

**Endpoint-scoped versus target-scoped.** The `TESTS` array in `phase-02-setup-and-inputs.md` is the endpoint-scoped set: verdicts attach only to eligible shapes. The nine rows in the Infrastructure and exposure matrix are target-scoped sweeps and do not belong to one shape, so `pending` will never list them. Each row requires one `hunt/` angle file with a terminal Status, even when result is `DEAD` or mode-inapplicable `SKIPPED` with reason.

Every exact shape tested gets its own `test` event. Bind verdict to evidence for that shape:

Compute binding with `$EP shape <METHOD> <concrete-url>` before append. Copy output exactly into `evidence_shape`; do not hand-normalize IDs or query strings.

```bash
$EP append --json '{"kind":"test","method":"GET","url":"<concrete url>","test":"ssrf","result":"dead","note":"controlled URL mutation rejected","evidence":"raw/responses/ssrf-dead.json","evidence_shape":"GET https://target/path"}'
$EP append --json '{"kind":"test","method":"POST","url":"<concrete url>","test":"idor","result":"confirmed","severity":"high","report":"reports/REPORT-03.md","evidence":"raw/responses/idor-summary.json","evidence_shape":"POST https://target/path","baseline_evidence":"raw/responses/idor-owner-control.txt","attack_evidence":"raw/responses/idor-cross-account.txt","verification_evidence":"raw/responses/idor-owner-verify.txt"}'
```

`test` must use exact canonical name in `TESTS`. Do not substitute aliases such as `graphql` for `graphql-authz` or `cache-deception` for `cache`. `result` is mandatory and exactly `confirmed` | `dead` | `partial` | `skipped`; do not use `verdict`.

Evidence contract:

- `confirmed` and `dead` require existing target-relative `evidence` and exact `evidence_shape` equal to eligible shape.
- `confirmed` also requires `attack_evidence`. Require `baseline_evidence` for differential, auth, access-control, workflow, and business-logic claims. Require `verification_evidence` when claim changes state or depends on owner-side observation. Use `not-applicable: <reason>` only when that evidence role genuinely does not apply.
- One report may cover several endpoints only when every endpoint has its own event and individual reproduction evidence. Never copy one confirmed verdict across related or unrelated shapes.
- `partial` requires exact gap and existing evidence for work completed so far. Missing account, object, workflow state, browser access, or owner verification is PARTIAL, not DEAD.
- `skipped` is reserved for explicit policy exclusion and requires exclusion source. It does not count as full completion.
- `N/A` exists only at class eligibility level when no relevant sink or state exists. `PENDING` means eligible shape has no controlled terminal verdict. `DEAD` means controlled evidence disproved exact hypothesis.

**A `dead` verdict is worth as much as confirmed one** when it carries controlled evidence. Without it goal cycles re-test what you already disproved.

### Browser-backed retry for challenged API shapes

A direct `curl` response of `403`, `406`, client challenge, captcha HTML, login HTML, or unexpected HTML is not proof endpoint is dead. Without evading the block, replay once through authenticated CDP or in-page `fetch` using correct live profile and normal application headers. Save direct response and browser-backed response. If browser replay cannot be made, mark exact shape PARTIAL with challenge evidence. Never turn challenge page into DEAD.

After a class has its eligibility file and terminal events, render the human checklist:

```bash
python3 "$COVERAGE_MATRIX" . render
```

## Class matrix

Full territory. Technique detail is in the ref, never here. `A` means controller-only because work uses a browser, an identity, or mutable state. `B` means independent and stateless, so it may be delegated. A target with no accounts still runs all applicable B work and the browser-safe unauthenticated subset of A.

### Infrastructure and exposure - `ref-infrastructure-techniques.md`, `ref-exposed-secrets-techniques.md`

**All target-scoped.** These are sweeps over the target, not verdicts on a shape, so `pending` will never list them. Each gets a `hunt/` angle file with a terminal Status. Anything they discover that *is* an endpoint gets added to the catalog and then tested per-shape by the groups below.

| Record ID | Class | Stage | Modes |
|---|---|---|---|
| `public-admin-debug` | Public admin / debug surfaces | B, target | all |
| `exposed-code-config` | Exposed code and config artefacts: source maps, `.git`, `.env`, backups | B, target | all |
| `information-disclosure` | Information disclosure (stack traces, internal hosts, version leaks) | B, target | all |
| `dns-takeover` | DNS misconfiguration, subdomain takeover | B, target | all |
| `cloud-storage` | Cloud storage misconfiguration (open buckets, writable objects) | B, target | all |
| `open-backends` | Open backend services (metrics, actuator, Hasura, Supabase, Swagger) | B, target | all |
| `bundle-secrets` | Secrets in bundles and source maps | B, target | all |
| `auth-aware-infra` | Auth-aware infrastructure: what authenticated session reveals that unauth recon could not | A, target | any authenticated identity |
| `websockets` | WebSocket discovery: enumerate every WS endpoint | B, target | all |

Each target-scoped row requires its own angle file and machine-readable record. Write record immediately after terminal conclusion, then render matrix. `status` is one of `confirmed`, `dead`, `partial`, `not-applicable`, or `policy-excluded`; `reason` and `angle` are mandatory. `not-applicable` means no relevant target sink or state. Missing mode, identity, object, or prerequisite is `partial`. `policy-excluded` requires exact program exclusion source. Neither counts as full completion.

```bash
ROW_ID="<record ID from table>"
ROW_STATUS="<confirmed|dead|partial|not-applicable|policy-excluded>"
ROW_REASON="<what was tested and terminal result, or exact blocker>"
ROW_ANGLE="hunt/phase-02-<one-row-slug>.md"
jq -n --arg status "$ROW_STATUS" --arg reason "$ROW_REASON" --arg angle "$ROW_ANGLE" \
  '{status:$status,reason:$reason,angle:$angle}' \
  > "$R/coverage-target/$ROW_ID.json"
python3 "$COVERAGE_MATRIX" . render
```

Do not combine several target rows into one angle file. One-to-one records make missing infrastructure coverage visible instead of hiding it under an aggregate `infra` verdict.

### Server-side execution - `ref-ssrf-techniques.md`, `ref-xxe-deserialization-techniques.md`, `ref-file-upload-techniques.md`

| Class | Stage | Modes |
|---|---|---|
| SSRF on any URL / webhook / integration / image-fetch field (`ssrf`) | B | all |
| SSTI (server-side template injection) (`ssti`) | B | all |
| XXE (`xxe`) | B | all |
| Deserialization (`deser`) | B | all |
| JNDI / Log4Shell (`jndi`) | B | all |
| Path traversal / LFI (`lfi`) | B | all |
| Open redirect (server-side, SSRF chain candidate) (`redirect`) | B | all |
| Upload server-side processing: thumbnailer, AV, ffmpeg, pandoc, ImageMagick (`upload`) | B | all |
| Upload surfaces, UI side: oversize, bad MIME, `x.php.png`, traversal filename, SVG/HTML render, EXIF (`upload`) | A | RICH, PARTIAL |

### Access control - `ref-access-control-techniques.md`, `ref-graphql-techniques.md`

| Class | Stage | Modes |
|---|---|---|
| IDOR matrix, cross-account replay (`idor-x`) | A | two authenticated identities, regardless of RICH or PARTIAL label |
| UI-reachable IDOR and access control (`idor`) | A | RICH, PARTIAL |
| Unauthenticated API access (`unauth-access`) | B | all |
| Sequential / predictable ID walk (`id-walk`) | B | all |
| **Path bypass for authorization** (normalisation, traversal, encoded segments) (`path-bypass`) | B | all |
| **HTTP method override** (`X-HTTP-Method-Override`, `_method`) (`method-override`) | B | all |
| **API versioning bypass**: replay each shape on derived `/v1`..`/vN`, unversioned, header, and query variants, including write verbs, even when recon observed only one version (`api-version`) | B | all |
| Function-level access: admin and internal wordlist (`func-level`) | B | all |
| GraphQL access control and introspection (`graphql-authz`) | B | all |

`api-version` eligibility is derived, not discovered. Include every shape carrying a version marker: path `/vN/`, `version=`/`api-version=` query, `api-version`/`LD-API-Version`-style header, `vnd.*.vN` content type. When no marker was observed, still include a bounded set of representative API operations (auth, object read and write, admin, workflow transitions) and probe `/v1`, `/v2`, `/v3`, and unversioned spellings. One test event per eligible shape covers its derived variant set: replay the original request across versions and across verbs the variant accepts (GET plus POST/PUT/PATCH/DELETE). Compare status, schema, and fields between versions; older versions often keep weaker authz or extra fields after the current version adds controls. Uniform 404 across variants is `dead` evidence.

### Authentication and session - `ref-auth-techniques.md`

| Class | Stage | Modes |
|---|---|---|
| JWT analysis: alg confusion, weak secret, claim tampering, audience confusion (`jwt`) | B | RICH, PARTIAL |
| Session management: fixation, revocation, logout, concurrent sessions (`session`) | A | RICH, PARTIAL |
| OAuth / OIDC / SAML: redirect_uri, state, code reuse, binding, postMessage leakage (`oauth`) | A | RICH, PARTIAL |
| **Password reset / email change / magic link** (`pwreset`) | A | RICH, PARTIAL |
| **Token in URL / referer leakage** (`token-leak`) | B | RICH, PARTIAL |
| **SIWE / wallet authentication** (nonce reuse, signature replay, chain-id) (`siwe`) | A | RICH, PARTIAL |
| Auth bypass on pre-auth endpoints (login, activate, reset, verify) (`preauth-bypass`) | B | all |

### Business logic - `ref-business-logic-techniques.md`

| Class | Stage | Modes |
|---|---|---|
| **Numeric tampering**: price, quantity, discount, currency, sign, precision (`numeric`) | A | any authenticated identity |
| **Mass assignment**: `role`, `verified`, `kyc_level`, `is_admin`, tenant id (`massassign`) | A | any authenticated identity |
| Race conditions: TOCTOU, double-spend, lost update (`race`) | A tail | any authenticated identity |
| Idempotency and replay (`idempotency`) | A tail | any authenticated identity |
| **Workflow step-skip / state-machine bypass** (`workflow`) | A | RICH, PARTIAL |
| HTTP method swap (logic side) (`method-swap`) | A | any authenticated identity |
| Entitlement and plan bypass (`entitlement`) | A | any authenticated identity |

### Client-side and protocol - `ref-injection-techniques.md`

| Class | Stage | Modes |
|---|---|---|
| DOM XSS, postMessage (`domxss`) | A | all (CSRF needs a session: RICH, PARTIAL) |
| **CSWSH** (WebSocket origin check) (`cswsh`) | B | RICH, PARTIAL |
| **Cache deception and cache poisoning** (`cache`) | B | all |
| **Header injection** (Host, X-Forwarded-*, CRLF) (`header-inj`) | B | all |
| **Second-order**: plant in one surface, fire in another (`second-order`) | A | RICH, PARTIAL |
| API abuse patterns, subdomain-specific behaviour (`api-abuse`) | B | all |

### Injection, demoted subset - `ref-injection-techniques.md`

| Class | Stage | Modes |
|---|---|---|
| SQLi, NoSQLi, OS command, CSV/formula, GraphQL injection (`injection`) | B | all, **lowest priority** |

**Read the demotion precisely.** What produced zero confirmed origins across the last 100 reports on ~107 hours was *systematic parameter fuzzing for SQLi, NoSQLi, command and CSV injection*. That specific activity is demoted: opportunistic only, on params already surfaced, after everything above it.

It is **not** a demotion of SSTI, path traversal / LFI, or header injection. Those sit at normal Stage B priority in their own groups above. SSTI is server-side RCE, and an ImageMagick-driven arbitrary file read was a confirmed critical.

**Skip outright:** CORS as a standalone (note only a credentialed read of real secrets found incidentally). Registration / login enumeration, account-existence and timing oracles. Rate-limit absence as a standalone. Note one of these only when it directly enables an ATO or mass-data chain, in which case it belongs to Stage C.

