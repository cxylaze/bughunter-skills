> [!IMPORTANT]
> Public reference prompt; private helpers, infrastructure, RAG, accounts, and orchestration are not included. Replace every `$YOUR_*`, `<YOUR_*>`, and project-specific command before use (see [ADAPTATION.md](../ADAPTATION.md)). Never commit secrets.
>
> **Local safety override wins.** The override in `../SKILL.md` (cxylaze bug hunter, 2026-12-24) and standing rules supersede conflicting legacy text here or in the detail files: authorized in-scope targets and researcher-owned dummy accounts only, clear-cash gate before deep hunting, no real-user data/funds, no brute-force/DDoS/aggressive scanning/credential spraying, obey program rules (including mandated headers/rate limits), never store secret values in `sensitive/` or prompt files, submit nothing without cxylaze bug hunter approving that exact report. Where any detail conflicts, this override wins.

# Phase 2: Sweep

Target: `{{target}}` · Scope: `{{scope}}`

Breadth-first coverage in one session: work the catalog by class, controller runs session-bound classes, delegate stateless ones, every eligible shape gets a verdict. Coverage, not bug count — leave later cycles a map of what died. Don't multiply classes over static/unrelated routes or abandon the catalog for one lead; chaining is Stage C. Scripts/schemas/full matrix: detail files at the end, open before that part.

## Before testing a class

Read `$YOUR_HELPERS_ROOT/coverage-angles.md` (angle ledger per hypothesis), the matching `ref-<class>-techniques.md`, and `$YOUR_RESOURCE_GUIDE`. Add the semantic-confusion ref for parser/proxy/normalization differentials, Next.js ref for confirmed Next.js, browser-state ref for `domxss`/`oauth`/`cache`/`csrf`/postMessage (exact names in setup detail). Skim `hunt-examples-INDEX.md` when stuck, checking Status/triage before reusing a claim; record files consulted and retrieval status on the angle. Read `$YOUR_HELPERS_ROOT/report-format.md` now — canonical report format. Test events plus the 47-row matrix (`hunt/phase-02-coverage.md`) are the completion authority, not prose; never hand-edit it, re-render after each class/row. A prior verdict doesn't close an untested mechanism, identity, or method.

## Scope and lanes

`raw/scope-hosts.txt` is canonical: listed asset plus evidence-backed first-party functional siblings (signup/login/account/UI/API/billing; evidence in `functional-sibling-hosts.tsv`), even if program text names only `www.X`. No broadening from passive subdomains; third-party IdP/captcha/analytics/CDN/support/payment stay external; explicit program exclusion overrides.

You are the single controller for browsers/accounts. Lane comes from actual auth in `hunt/phase-01-access.md` (`## ACCESS MODE`, first line), not the label: two identities = bidirectional, one = single, zero = UNAUTH. Never default to UNAUTH on parse failure — read the contract by hand.

| Mode | Controller | Subagents |
|---|---|---|
| RICH | Normally two identities; verify both, bidirectional + single-account | Full |
| PARTIAL | Two = bidirectional, one = single, zero = UNAUTH behavior | Full, filtered by auth |
| UNAUTH | Browser-safe DOM XSS, postMessage, open-redirect, cache deception, clean profile | Full, reprioritised |

UNAUTH is productive, not degraded (corpus: 31 findings, 13 criticals, no account). Don't retry registration/wait. Phase 1 profiles stay leased to Phase 3: never release, `systemctl`-start, bare-acquire, repair, or relabel; saved-auth replay, browser coverage partial, continue. New leases via `browser-lease.py`, run-scoped owner. No VNC.

## Setup, inputs, OOB

Run the setup detail block: guards, API-spec import, candidate seed, catalog rebuild, resource-graph validation, mobile import, mode/profile/CDP parsing, threat-model derive/validate, identity auth/lease/live checks, identity-lane + provenance records, clearing stale completion records. Only the controller fires the intervention wait; discussion doesn't resolve it; `continue` before resuming, re-fire if still blocked.

Inputs (full list in setup detail): Phase 01 access contract, Phase 00 recon, `raw/endpoints.json` via the `endpoints` CLI (the spine), recon/JS/source-map/operation-candidate/route files, auth files, scope hosts, resource graph, threat model (amend proven-wrong inferences per detail; scope stays program text + `scope-hosts.txt`), mobile handoff (every candidate mandatory), and `sensitive/SENSITIVE-FINDINGS.md` — each untested secret becomes a `P01-SECRET-<n>` lead with minimal liveness check (live = normal report; never copy the value), internal/admin URLs become candidates, anomalies become class leads. Logged-but-untested is a drop. `hunt/account-creation-process.md` is context only, never to revive a dead session.

OOB: stand the listener up once in setup, hand `$OAST_URL` to callback classes (SSRF, XXE, deserialization, SSTI, JNDI, blind injection), poll interactions. VPS listener when public OOB is blocked or the response must be controlled; VPS only listens/serves, never outbound recon (that runs on `$YOUR_RESEARCH_HOST`). Record phase-owned listeners/processes/vhosts in `raw/phase02-owned-listeners.md` with exact teardown, verify teardown after the final poll, never stop another target's identifier. Closing the terminal isn't cleanup.

Replay and mobile lane (setup detail): replay is explicit, host-scoped, no redirects, redacted, `--confirm` + `--include-sensitive`, output sensitive, index/operation/modifications/response/restore recorded. Each mobile candidate gets a `MOBILE-<id>` lead, dedupes against coverage, uses P01 identities/objects, ends exactly `confirmed` (medium+, report preserving origin)/`disproved`/`partial`/`blocked` with existing evidence and exact note; disproved never enters `reports/`, P06, or P07.

## Testing policy

- Dependency-confusion/package-namespace claiming is retired: no claimability enumeration, claiming, placeholder publishing, or findings.
- Auth and test-payload headers (Host injection, XFF for SSRF) are the payload; everything else follows program rules and the override.
- No generic login/password/OTP/MFA/reset/resend/lockout spraying. Rate-limit absence isn't a standalone finding; bounded rate/scale only at the end to prove a confirmed flaw's impact.
- A is clean control. Dual: cross-account first, then B disruptive; never B→A lockout transfer, counter rotation, or cooldown waits. Single: preserve the account until other checks are terminal.
- Stop disruptive work at the first signal: `429`, `Retry-After`, attempt warning, captcha/MFA step-up, resend cooldown, unexpected `401`, session revocation, password-change effect, lockout email. Record `partial`/`skipped` with evidence; continue unaffected work.
- Non-destructive = no deletion/lockout/DoS/irreversible/spam, not read-only: state-changing verbs in bounds as the mechanism, on owned objects, reversible, restore, record touched objects.
- Web/API only; mobile is separate except the imported lane and UNAUTH artifact-secret exception.

## Objective and evidence

Done = every applicable class worked across every eligible shape, not a bug count. Canonical endpoint-scoped names are the 38 in the setup detail's `TESTS` array; use them exactly, never aliases (`graphql` ≠ `graphql-authz`, `cache-deception` ≠ `cache`).

`$EP pending --test <class>` is an upper bound, one source only. Build `raw/eligibility/<class>-eligible.txt` from catalog/browser/mitm/API-doc/GraphQL/JS/source-map/route-manifest candidates, filtered to scope hosts and the class's sink/state (examples in eligibility detail). A candidate survives never firing in the browser. Every operation candidate listing the class must be eligible; static-only/unfired/missing-state/blocked = `partial`, never exclusion. Only schema-valid `raw/orphan-exclusions.jsonl` exempts (duplicate/alias, policy exclusion, third-party host, parser artifact; file evidence each). Write `<class>-reason.txt` for every class; missing files mean never routed. Remaining = `pending ∩ eligible`; run `$EP coverage-fill` first. Unexercisable eligible = `partial` with exact gap; `skipped` only policy exclusion naming its source.

Each tested shape gets its own `test` event, `evidence_shape` copied exactly from `$EP shape`. `result` is exactly `confirmed|dead|partial|skipped`. `confirmed`/`dead` need existing evidence + matching shape; `confirmed` also attack evidence, baseline for differential/auth/access/workflow/logic claims, verification when state/owner observation matters. Multi-endpoint reports need per-endpoint events/reproductions — never copy verdicts across shapes. `partial` = exact gap + evidence so far; missing account/object/state/browser/verification is PARTIAL, not DEAD. `skipped` isn't completion; `N/A` is eligibility-level only; evidenced `DEAD` is worth as much as confirmed. Challenge/captcha/login-HTML replies aren't dead: replay once via authenticated browser, save both, else PARTIAL.

Nine infrastructure rows are target-scoped: each its own angle file + `raw/coverage-target/<row-id>.json` (statuses/schema in eligibility detail; missing prerequisite = `partial`; `not-applicable`/`policy-excluded` aren't completion). Never aggregate `infra`; discovered endpoints join the catalog. Full matrix in the detail; in brief:

- **Infra/exposure (target):** admin/debug; exposed code/config; information disclosure; DNS takeover; cloud storage; open backends; bundle secrets; auth-aware infra (controller); WebSockets.
- **Server-side:** `ssrf ssti xxe deser jndi lfi redirect` and server `upload` processing delegable; upload UI (oversize, bad MIME, `x.php.png`, traversal filename, SVG/HTML, EXIF) controller, RICH/PARTIAL.
- **Access:** `idor-x` controller/two identities, `idor` controller RICH/PARTIAL; `unauth-access id-walk path-bypass method-override api-version func-level graphql-authz` delegable. `api-version` eligibility is derived (version markers, else representative set on `/v1`–`/v3` + unversioned; uniform 404 = `dead`).
- **Auth:** `jwt token-leak preauth-bypass` delegable; `session oauth pwreset siwe` controller RICH/PARTIAL (`preauth-bypass` all modes).
- **Business (controller):** `numeric massassign method-swap entitlement` any authenticated identity, `workflow` RICH/PARTIAL, `race`/`idempotency` in the tail.
- **Client/protocol:** `domxss second-order` controller; `cswsh` (RICH/PARTIAL), `cache header-inj api-abuse` delegable. DOM XSS/postMessage/cache all modes; CSRF needs a session.
- **Injection demoted:** systematic SQLi/NoSQLi/command/CSV fuzzing is lowest priority, opportunistic on surfaced params after everything above. SSTI/LFI/header-injection are not demoted. Skip standalone CORS (note only incidental credentialed secret reads), enumeration/timing oracles, rate-limit absence — unless directly enabling an ATO/mass-data chain (Stage C).

## Stage A: controller

Only you navigate Phase 1 profiles, serially. Dual: A control/attacker, B victim/verification/later-disruptive. Single: auth-vs-unauth + reversible own-account; cross-account inapplicable, not degraded. Unauth: one clean profile leased for Closeout, browser-safe subset + stateless.

**Browser pre-pass** (≤15 min, ≤10 routes, A only; baseline health first, unhealthy A = partial + saved evidence): find operations the catalog lacks, not the deep P05 hunt. Priorities and the flow-diff script are in the stages detail (navigation; account/team/role; settings/security/SSO; billing/workflow; upload/import/webhook/export/sharing). Correlate action→request; flag client-only paywalls/gates, hidden routes, disabled controls, JS-added params. Append requests/candidates; discovery isn't a verdict. One terminal ledger row per workflow (`tested|mapped|partial|blocked`), ≤1 safe happy-path action, nothing irreversible, uploads first. New ops enter eligibility before finishing.

Work `pending ∩ eligibility` for controller classes, preferring successful-identity shapes. **Order:** 1) baseline health → `raw/identity-health-before.json`; 2) nondestructive browser; 3) dual access control; 4) reversible state, happy path first, restore after; 5) disruptive tail after subagents.

**Bidirectional matrix** (both identities authenticated, any label): build `raw/identity-object-map.json` (A- and B-owned ID, operation, ownership proof, parent/tenant, state, read/write per object type — full type list in stages detail; don't stop at the first type). Missing object: smallest reversible creation, happy path saved; uncreatable = PARTIAL, not DEAD/N/A. Per operation: A→A/B→B controls, B-as-A, A-as-B, unauth if safe, reversible write marker verified owner-side then restored, never deletion first; separate `idor-x` event with attacker + owner evidence. Dead browser: saved-auth replay, no relabeling, PARTIAL without owner verification. Single/unauth: ops stay eligible, PARTIAL per shape with identity count; N/A only if no cross-account op exists.

## Stage B: stateless fan-out

Every mode, once eligibility exists. Parallelize by independence, not rows; cap 3–4 subagents, four only with four real bundles: **Exposure**, **Infrastructure/protocol**, **Server-input A** (SSRF/LFI/redirect/isolated upload), **Server-input B** (SSTI/XXE/deser/JNDI/injection) — contents/exclusions in stages detail. Never delegate browser, cross-account, workflow, logic, race, reset, logout, or IDOR-X. Fewer bundles on small surfaces.

Queue leads in `raw/leads.jsonl` before dispatch; dedupe, re-read after compaction, update terminal on return. Brief fully: URL/field/parameter, class + ref, auth state, OAST URL. Subagents never touch CDP/Chrome, default unauthenticated (copied auth only exact read-only, non-rotating/non-consuming), never share an identity, never login/OTP/MFA/reset/race/rate/lockout work, never contact the user or write `reports/`; `set +u`, append own events, return detected provenance and one JSON verdict per lead (schema in stages detail). Keep verdicts, not transcripts.

## Disruptive tail

Only after cross-account terminal + subagents returned. Dual: B sacrificial, A rechecked after each B test, never preserve B for closeout. Single: preserve identity, reversible logout/token replay last. Unauth: authenticated N/A, pre-auth low-volume owned identity only.

Checklist first (items in stages detail: logout, token replays, revocation, `password-email-change`, `reset-completion`, counters, resend, race, idempotency), each terminal with reason/evidence; dual always includes the two named items, low priority ≠ N/A. Session sequence: baseline/snapshot, logout, replay access + refresh, protected resource; unexercised existing refresh token = `partial`. Minimum proof: race two concurrent reversible requests, ceiling five; identity failures need a concrete hypothesis, B only, ≤3 attempts (one before advertised lockout); no evasion rotation or A after B's stop; one email/SMS unless replay/reset is the hypothesis. Write `raw/phase02-disruptive-tail.json`; `completed` only if every applicable item completed.

## Stage C: chain

Mandatory after A+B verdicts; don't recreate the completion record until all checks finish. Top severities were combinations no later single-angle cycle sees. Input: reports, all angle files, leads, `confirmed`/`partial` events; ask of every pair whether A supplies B's precondition. Paid shapes (full table in detail): stored content + permissive CORS → ATO; SSRF + redirect/rebind → metadata; disclosure + IDOR → mass extraction; auth bypass + IDOR → mass PII; bundle secret + accepting API → privileged access; combined OAuth defects → ATO; logic flaw + no cap → scale; second-order → stored impact.

Scale pass per confirmed medium: repeatable, cross-tenant, bulk money/PII, victim interaction removable? No scale-dependent flaw = `not applicable`, no rate traffic. Owned objects, minimum proof, no real-ID enumeration; identity endpoints B-only/three attempts, no auth throughput in single/unauth; reversible repeats ≤5; no counter-bypass rotation unless it's the confirmed root cause; throttle/losing B ends the pass, recorded.

Same root further: edit report, bump severity, `## Escalation` + `Escalation of:`. New root: new report referencing parents. Dead chain: `DEAD` in angle file; catalog `kind:"chain"`. Every report needs concrete `## Chain value` (incl. `standalone`) before `raw/stage-c-complete.json` (detail script). Mid-sweep: file provable severity, note escalation, keep sweeping.

## UNAUTH lane

UNAUTH/zero identities: Stage A = DOM XSS, postMessage, open-redirect, cache deception; auth classes stay eligible, PARTIAL per shape (N/A only with no sink/state); Stage B off sessions. By recon Surface shape: `crypto-web3`/`mobile-first` lean in; `saas-b2b`/`consumer-b2c` expect thin, say so; `infrastructure`/`mixed` judge from catalog. Priority: 1) artifact secrets; 2) exposed unauth services; 3) unauth API/BOLA; 4) pre-auth bypass; 5) CI/supply chain excl. namespace takeover. Only mobile exception: in-scope app on crypto/mobile-first target, APK/IPA secret extraction only.

## Recording

`hunt/` is cross-compaction memory; DEAD ends matter more than wins. Angle file before testing, one per file (`phase-NN-<slug>.md`, next free NN; `CLOSEOUT.md`/`RECON-NOTES.md` reserved): Angle/Hypothesis/Tried/Result/Status, Status last `DEAD|PARTIAL|SKIPPED|CONFIRMED-<SEVERITY>`. Extend PARTIAL/CONFIRMED in place; subagent confirmations are your angles.

Sole report writer: MEDIUM+ confirmed → `reports/REPORT-NN.md` now, before the next angle; low/info in `hunt/` only if they chain. New root = new file, same root further = edit. Exact heading order, severity as one bare uppercase word, and `stamp_report` provenance (found-by incl. delegated lead/model/effort verbatim) are in the stage-C detail. Impact = demonstrated attacker action; unproven precondition = PARTIAL, don't file. No platform submission here; submit only after cxylaze bug hunter approves the exact report. Close the catalog loop with the `test` event.

## Stop condition

Done when: coverage validates, 47 rows terminal; every remaining file empty; medium+ reported; angles/leads terminal; Stage C recorded per finding; lane/tail records valid; mobile validates with evidence. Budget ~90–120 min; wildcards won't clear — matrix order, record unreached work, truthful partial over padded complete.

Never: depth before coverage; shape without `test` event; systematic injection sweep; standalone CORS/enumeration; subagent on Chrome/reports/user; >3–4 subagents; shared identity/object/browser/workflow between actors; skipping bidirectional replay; disruptive work before normal coverage; B→A lockout transfer or counter rotation; skipping/thinning UNAUTH Stage A; defaulting to UNAUTH; releasing/restoring Phase 1 profiles; out-of-scope hosts; forbidden headers; VNC. (Full list in stage-C detail.)

Finish with the stage-C detail's gate script verbatim (validations, orphan audit, records, lead/OAST/listener checks, finish event). Any failure = incomplete; finish the work instead of stamping.

## Detail Files

Same directory as this file (`references/` in the skill folder):

- `phase-02-setup-and-inputs.md` — setup/provenance/OOB scripts, testing policy, inputs, replay, mobile lane. Open with `muse.read` before setup, replay, or mobile work.
- `phase-02-eligibility-and-matrix.md` — eligibility construction, evidence examples, target-record schema, full class matrix incl. derived `api-version`. Open with `muse.read` before eligibility or dispatching a class.
- `phase-02-stages-a-b-tail.md` — unauth acquire and browser pre-pass scripts, bidirectional matrix, Stage B bundles/contract/ledger schemas, tail record script. Open with `muse.read` before Stage A, B, or the tail.
- `phase-02-stage-c-recording-finish.md` — Stage C completion script, UNAUTH corpus examples, recording rules, stop condition, prohibitions, finish-gate script. Open with `muse.read` before Stage C and always before stamping finish.
