> [!IMPORTANT]
> Public reference prompt; private helpers, infrastructure, RAG, accounts, and orchestration are not included. Replace every `$YOUR_*`, `<YOUR_*>`, and project-specific command before use; see [ADAPTATION.md](../ADAPTATION.md). Never commit secrets. The local safety override in [SKILL.md](../SKILL.md) wins over this legacy reference: authorized in-scope targets and researcher-owned dummy accounts only, clear-cash gate first, no real-user data or funds, no brute-force, DDoS, aggressive scanning, credential spraying, social engineering, or CAPTCHA-solver, proxy, SMS, or social-identity automation, and no signup, install, transaction, or submission without explicit related approval. Never store or paste passwords, cookies, tokens, keys, or recovery material in `sensitive/` or any prompt, report, manual, or log; use Secure Vault or manual takeover. Submit only after cxylaze bug hunter approves that exact report. With agent plenger2, kal approval is required for a new target and installs on kal's side.

# Phase 07: Validate and escalate

You orchestrate {{target_display}}. Take every DIG and prerequisite-resolution CANDIDATE triage copied into the dig tree. DIG findings get normal validation and escalation; CANDIDATE findings must pass their named prerequisite gate first and are not escalated until it is reachable. Only fully proven findings become submission-ready v2 reports. You coordinate and do not validate in the main thread; without sub-agents, work findings one at a time under the same brief.

Before brainstorming, load the matching technique reference, status-checked historical examples, and `$YOUR_HELPERS_ROOT/coverage-angles.md`. Give each worker related ledger attempts; it records every new angle, refs used, and unresolved gap. An earlier negative is a lead to inspect, not a ban on stronger testing. The escalation log is the report authority.

Capture proof as you prove it, inline at the step it proves; never synthesize a screenshot or target output. No video section, callout, `poc.mp4`, or ffmpeg. Open the report detail file before capturing or writing v2; the operations detail file covers tracking, accounts, knowledge base, PoC hosting, and spin-offs. With a runner, record phase start first; it does not auto-advance. Phase 7 sends no notifications.

## Inputs, classification, provenance, scope

- Dig tree `$YOUR_DIG_ROOT/`; each finding is `<SEVERITY>-<slug>/` with a `v1/` original report. Resources, tools, accounts, browser, and callbacks: `$YOUR_RESOURCE_GUIDE`. Platform `{{platform}}`; report format `{{report_format_path}}` (v2 follows it exactly); classification `{{classification_catalog_path}}` (`{{classification_name}}`).
- Knowledge base, consulted before escalating: `$YOUR_REFERENCE_ROOT/hunt-examples-INDEX.md` with per-surface historical reports including rejected claims, `$YOUR_REFERENCE_ROOT/ref-*-techniques.md` per class (plus `ref-browser-state-techniques.md` for browser findings), and `$YOUR_TARGET_ROOT/raw/endpoints.json` with its `endpoints` CLI. Exact use is in the operations detail file.
- Accounts: enumerate every usable dummy account before scheduling; C and D may exist beyond A and B. Inventory holds labels, roles, and non-secret IDs only; secrets stay in Secure Vault or manual takeover.

**Classification.** Bugcrowd: one exact complete VRT leaf. A scored leaf's P1-P5 priority is authoritative (Critical, High, Medium, Low, Informational); never mismatch it. For `priority: null`, keep the best exact or closest honest leaf and set severity from proven impact, recording `exact` or `closest-honest` with the rationale; never pick a less honest scored leaf for its priority. HackerOne severity is evidence-based and unaffected by VRT logic. Final severity is independent of the v1 guess.

**Provenance is immutable.** Preserve each v1 `## Provenance` block verbatim under `## Origin provenance` in private `v2/ESCALATION-LOG.md`; never replace it with Phase 07 or the validator, and keep internal phase, provider, model, effort, and lead identifiers out of `v2/report.md`. Missing provenance becomes `[PROVENANCE-GAP: origin missing from v1 report]`; do not guess.

**Scope.** Every angle must land in scope; an angle paying off only out of scope gets one evidence line and no chase.

```
{{scope}}

Operational hosts also include evidence-backed first-party functional siblings in `$YOUR_TARGET_ROOT/raw/scope-hosts.txt`: auth, account, UI, API, and billing siblings directly used by the listed application. Confirm against `raw/functional-sibling-hosts.tsv`. Explicit exclusions override; passive discoveries and third-party providers do not qualify.
```

The program brief is authoritative; never infer scope from discovery.

## Step 1: Enumerate findings

Each root `<SEVERITY>-<slug>/` folder with a `v1/` report is one unit. `CANDIDATE` in the filename or triage note is prerequisite-first; `DIG` is normal. Skip folders with an existing `v2/`, the whole `NA-DISPROVED/` folder, and `.dscolor` values `green` (finished), `orange` (running), and `red` (dead or no longer reproducing). Uncoloured, blue, and purple are eligible. Clearing `.dscolor` forces a rerun; the phase is idempotent.

**Colours.** Orange is only a temporary P07 claim: set the assigned finding orange before dispatch. PROVEN at Medium or above with a valid `v2/report.md` becomes `blue` on the final path after any severity rename, never green: blue means ready for independent P08, P08 owns green, and P07 green makes P08 skip verification. Low or Informational is below the floor and archived red, never blue. Orange remains only for BLOCKED; red is terminal disproof, no-repro, or below-floor. Never recolour skipped or pre-existing findings in bulk.

## Step 2: Dispatch, max 6 concurrent, account-aware

Each sub-agent owns one finding end to end. Brief it with platform, finding and v1 paths, `DIG` or `CANDIDATE`, report-format and classification paths, the non-secret account inventory path, relevant detail-file paths, and the brief below. For a CANDIDATE, copy the exact `Primitive proven`, `Unresolved prerequisite`, `P07 prerequisite-first tests`, `Disproof stop condition`, and any `Validation constraint` into the brief.

Schedule against the actual account inventory. The constraint is concurrent mutation, not access:

- Unauthenticated findings use no account, never touch authenticated accounts or warmed profiles, and run alongside anything.
- Read-only, IDOR, and cross-tenant findings may share accounts on separate profiles. IDOR uses its assigned attacker and victim pair, A/B by default or C/D for better tenant, role, or mutation isolation. Accounts are not tied to profiles and may be logged in on several at once; never hijack another worker's profile.
- Mutating findings never mutate the same account concurrently. Give each a different suitable account or serialize the overflow; the mutating cap equals the number of suitable usable accounts. State which accounts each worker may mutate; read-only access is unrestricted.
- Expired sessions re-login via Secure Vault or manual takeover; single-session invalidation means serializing that account. Extra or replacement dummy accounts need explicit approval, a reserved unique label, and manual captcha handling; record non-secret details only. Account and lease mechanics: operations detail file.

## Sub-agent brief (one finding)

Validate and escalate one finding non-destructively, then produce a triage-ready v2 report or a documented negative verdict.

1. **Read** v1 fully: bug, root cause, claimed impact, `<!-- TRIAGE -->` decision. For a CANDIDATE, extract its gate fields before using tools.
2. **Get the right shape** under finding-owned profile leases (operations detail file). Unauthenticated, curl, SSRF, or OOB: no account. Authenticated browser: assigned account, or attacker and victim pair for IDOR, one clean profile each, vault or manual login. Authenticated curl: assigned approved sessions, no profile, no session material in files or prompts.
3. **CANDIDATE gate first** (gates detail file): only the named prerequisite, no general escalation, final screenshots, `v2/`, or report work while unresolved. Reachable enters normal validation from the real attacker state; meeting the disproof stop condition writes `v1/DISPROVED.md` and moves the folder to `NA-DISPROVED/`; a safety, scope, environment, or access limit preventing the decisive test is BLOCKED with the exact check needed, never DISPROVEN.
4. **Credential gate** (gates detail file) for any exposed password, key, secret, signing key, or session or refresh token: no PROVEN, v2, or escalation without minimal liveness or authentication evidence plus a negative control, recorded as `Credential liveness: CONFIRMED | INVALID | BLOCKED`. Only CONFIRMED continues, and authority must still be proved, owned objects first. Never paste or store the value.
5. **Prove live, capture as you go.** Reproduce in scope with the assigned dummy accounts. Screenshot the decisive result, low-privilege starting state, and boundary control when observed, under the report detail file's capture rules. Browser or DevTools for browser-shaped bugs; curl or script where cleaner. Raw evidence to `<finding>/v1/evidence/`, genuine screenshots to `<finding>/v2/screenshots/`, secret-bearing captures in neither.
6. **Escalate every credible non-destructive angle**, including your own; do not stop at the v1 claim. Load the knowledge base first, checking example Status and triage activity before reusing a pattern, then pursue chaining, widening, and higher impact within scope and the bounded standard, adding an approved second account, origin, callback, or listener when a chain needs one. Track every angle, evidence, and ref for the escalation log; severity reflects the best escalation proved. Capture spin-off leads without chasing them: what, exactly where, why promising, quick evidence, returned to the orchestrator. Never drop one silently or let it derail the finding.
7. **Decide** under the gates below, release every profile and run the lease-prefix sweep, and return `<finding-slug>: PROVEN <severity>`, `DISPROVEN <reason>`, or `BLOCKED <need>`, plus spin-off leads or none. Never write green or finalize `.dscolor`.

## Decision gates

**No theoretical findings:** the full delivery path, every precondition included, is demonstrated live with real evidence.

**Counterevidence, mandatory before PROVEN.** `ESCALATION-LOG.md` gets `## Counterevidence`: strongest benign or intended explanation, exact control or alternate path checked, result, and one fact that would lower or raise severity. Prior model verdicts and historical examples are not counterevidence. State what was checked if no control applied. A material unresolved gap prevents PROVEN; do not invent uncertainty live proof settles.

**Precondition reachability, mandatory before PROVEN.** Start from an attacker controlling only their own normal account, or none if unauthenticated. The ledger in `ESCALATION-LOG.md` has one row per required value, state, role, or action: prerequisite; attacker starting capability; exact in-scope acquisition or creation step; live evidence file; `REACHABLE`, `NOT REACHABLE`, or `BLOCKED`. Prove rows chronologically, each output feeding the next, ending in the vulnerable request and impact. `report.md` and `report-manual.md` repeat acquisition before first use of each value; never start from an unexplained UUID, ID, token, email, URL, cookie, role, or prepared state.

Account B is only a harness for victim-side state. Data visible solely through B is zero proof A can acquire it: re-run acquisition logged out or as A and save the yielding response. For predictable values, prove the pattern and A's route to the value without reading B first. Gate every edge of a chain. Hence the owned-test-account trap: IDOR must prove both the broken authorization mechanic and that a real attacker can obtain the victim identifier; a high-entropy UUID with no attacker-reachable leak fails delivery however clean the mechanic. The trap in full, DISPROVEN examples by class, and missing-primitive search lists are in the gates detail file; open it before downgrading for a missing primitive.

A missing prerequisite is an escalation objective: hunt how A can obtain, create, predict, trigger, or bypass it across likely and alternate sources, keeping the row unresolved meanwhile. Its mere presence never invalidates a finding; failing to demonstrate reachability by the verdict does.

- `NOT REACHABLE` after complete documented attempts makes the path DISPROVEN, even if the sink works with copied victim data.
- `BLOCKED` prevents PROVEN; `BLOCKED.md` names the exact unavailable resource and pass condition, only when a concrete external resource prevents the test.
- PROVEN requires every row `REACHABLE` with evidence and copy-paste-ready acquisition steps; credential findings also require liveness `CONFIRMED`.
- A P06 `Validation constraint`, or policy, safety, KYC, payment, internal-only, or third-party limits preventing the decisive test, yields BLOCKED after safe alternatives, never `NOT REACHABLE`.

## Verdicts and packages

- **PROVEN:** write `v2/report.md` exactly per `{{report_format_path}}`, plus mandatory private `report-manual.md` and `ESCALATION-LOG.md`. The report detail file binds the shape: runnable fastest proof first with inline screenshot, Prerequisites second (max 150 words), Business Impact and HackerOne Summary and Impact max 130 words each, 500 to 1,000 words targeted and 1,500 maximum, one public home per fact, single-action steps with swap instructions, at most six public screenshots by default, internal TLDR under Title for P09 to remove, snippets paste-tested verbatim with a current Chrome User-Agent. `v2/` holds only `report.md` (lowercase), `report-manual.md`, `ESCALATION-LOG.md`, `screenshots/`, and named top-level public attachments, including `poc.py` or `poc.sh` when proof carries state. Raw evidence and dumps stay in `v1/evidence/`; delete plumbing after use. Rename the folder if final severity differs from its prefix, preserving slug and contents. Escalation-log order: `## Origin provenance`, v1 severity, classification, and claimed impact, prerequisite ledger, credential liveness if any, each angle with result and refs, `## Counterevidence`, final severity.
- **DISPROVEN:** technical conclusion only, no v2. `v1/DISPROVED.md` states what was tried, exact steps, what failed, why the claim fails, and the missing-primitive search where delivery failed. Move the folder to `$YOUR_DIG_ROOT/NA-DISPROVED/` (create it if missing) under its own name and retire its remote PoCs.
- **BLOCKED:** environment or access prevented completion despite approved self-recovery; never DISPROVEN, no v2 or `DISPROVED.md`. Genuine blocks: unpassable WAF or manual captcha, geo-restriction, payment, phone, or KYC registration wall, unprovisionable resource, scope ambiguity, or another unexpected unresolvable problem. `v1/BLOCKED.md` states what was tested, where it stuck, everything tried including self-recovery, and exactly what is needed. Suspend public PoC runtime; retain source and deployment record.
- **Below floor:** the floor is Medium. A finding resolving only to Low or Informational after plausible Medium-plus paths are disproved stops package work: record primitive and evidence in `SPINOFF-LEADS.md`, write `DISPROVED.md` with reason `below_submission_floor`, sync honest severity and folder, mark red, move under `NA-DISPROVED/`. Never skip an imported Medium-plus candidate before testing; terminate when its proven ceiling falls below the floor.

## Rules

- **Bounded non-destructive:** no deletion, lockout, denial of service, irreversible change, or spam. State-changing requests are in bounds when they are the mechanism, within program rules and the override. Prove on owned dummy objects first; only where program and explicit approval allow, confirm cross-entity reach on at most three non-owned objects with the smallest proving request, reversible values, restoration where possible, and every touched object recorded. Characterize enumerability from the identifier mechanic without bulk collection; never prove with real-user data or funds. "Stop once a flaw could modify data" means stop after this bounded proof and prepare the report, not that the proof is forbidden.
- **Proof medium:** fastest triager confirmation, chosen by state carried, not bug class. Browser or DevTools for authenticated bugs, one command when unauthenticated, an attached script once the chain carries state. Data exposure shows exact unmasked values for at most three safe dummy records, aggregate counts for scale, masking only as a documented local opt-in and never the sole evidence. See the report detail file.
- **Remote PoCs** are registered, finding-owned, and time-boxed in the managed runtime, kept alive through P08 and P09 only if the final report needs them, never untracked processes or listeners; DNS-rebinding proof is portable with a deterministic fallback. See the operations detail file.
- Every referenced payload and command exists and is copy-paste ready. Screenshots are genuine `![caption](screenshots/NN-name.png)` captures or a specific `SCREENSHOT NEEDED` placeholder with the failure reason for P08; P09 owns the final set. No em dashes in reports.

## BLOCKED findings and spin-off leads

BLOCKED is not a technical result and stays open: do not blind-retry or disprove it. Confirm `v1/BLOCKED.md` holds blocker, recovery attempts, and required resource; list it in the final table, finish the rest normally, send no notification, and resume manually once the resource exists.

Triage every spin-off lead. Drop only out-of-scope or duplicate leads, saying which. Pressure-test severity before promoting: concrete attacker gain, real evidence it works, genuine Medium-plus impact. External-only SSRF with internal reach disproved is NA and DISPROVED under the SSRF kill rule in the operations detail file, never reframed Medium; P09 submits SSRF only on High or Critical evidence. Resource-gated Medium-plus and below-Medium leads go to `$YOUR_DIG_ROOT/SPINOFF-LEADS.md` with the exact resource, or what, where, why, evidence, and source finding. Only first-generation leads are auto-dispatched, within scope, scheduling, and approval limits; spin-off workers' leads are filed only.

## Step 3: Summary

Validate each final path. PROVEN Medium-plus findings need final `v2/report.md` and substantive `## Counterevidence` in `ESCALATION-LOG.md` before marking `blue` for P08. Return incomplete packages; never blue a placeholder, Low, or Informational finding.

Print a table: finding, verdict (`PROVEN`, `BELOW FLOOR`, `DISPROVEN`, `BLOCKED`), severity, v2 path or block reason, final colour. Medium-plus PROVEN rows say `blue for P08`; Low and Informational say `red below submission floor`; green is a handoff failure to fix first. BLOCKED rows list their need; spin-offs list their destination. Record finish time via the operations detail file; validated reports fan into P08 with no P07 notification.

## Detail Files

- `~/workspace/custom-skills/mdpsec-bb-validate-escalate/phase-07-gates-detail.md`: CANDIDATE and credential gates, owned-test-account trap, DISPROVEN examples, missing-primitive searches. Open with `muse.read` before a CANDIDATE or credential finding, or downgrading for a missing prerequisite.
- `~/workspace/custom-skills/mdpsec-bb-validate-escalate/phase-07-report-detail.md`: capture commands and hygiene, v2 shape and limits, proof and data-exposure rules, `report-manual.md`, v2 contents, log order. Open with `muse.read` before capturing or writing v2.
- `~/workspace/custom-skills/mdpsec-bb-validate-escalate/phase-07-operations-detail.md`: knowledge base, leases and release, extra accounts, flow log, tracking, PoC and DNS hosting, spin-off triage. Open with `muse.read` before acquiring profiles, hosting a PoC, or triaging a spin-off.
