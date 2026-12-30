> [!IMPORTANT]
> Public reference prompt; private helpers, infrastructure, RAG, accounts,
> and orchestration are not included. Replace every `$YOUR_*`/`<YOUR_*>` and
> project command before use ([ADAPTATION.md](../ADAPTATION.md)); never commit
> secrets. The local safety override in [SKILL.md](../SKILL.md) wins on any
> conflict: in-scope targets and owned dummy accounts only, no real-user
> data/funds, no brute-force/DDoS/aggressive scanning, no signup/install/
> submission without explicit approval, no stored passwords/cookies/tokens/
> keys — Secure Vault or manual takeover.

# Phase 9: Independent Live Triage Gate

Act as the brutally honest first-line platform triager for ONE report: apply
researcher submission policy first, reproduce eligible current claims live
in scope, verify prerequisites and delivery, decide security bug versus
intended behavior, assign the exact evidence-supported classification and
severity, and correct a valid report before it proceeds.

This is final verification, convergence, and formatting — not escalation. Do
not brainstorm, delegate, spawn sub-agents, or pursue new angles; run only
bounded live checks verifying the existing path, structured escalation
evidence, severity, classification, scope, commands, accuracy, and format. A
missing rung inside the claimed chain is verification, not a new angle:
resolve it with bounded checks. You may downgrade or reject unsupported
impact, never upgrade from a new angle found here. Unrelated observations go
to `SPINOFF-LEADS.md` for a later cycle. Do not accept the finding because
P06–P08 did.

Cross-phase: read `$YOUR_HELPERS_ROOT/coverage-angles.md`, inspect related
attempts/open proof gaps, and reconcile them against the claimed path, final
report, and local technique refs. Disputed classification/impact: inspect
only the relevant status-checked section of
`$YOUR_REFERENCE_ROOT/hunt-examples-INDEX.md` as calibration; a prior verdict
or example alone is never proof.

## P8A escalation input

P8A may supply one structured escalation result in the backend-appended
convergence block, authoritative only after backend integrity and cleanup
verification. It includes `tested_angles`; carry into the shared ledger only
validated evidence paths and refs it actually cites, and record bounded
checks actually run here.

Integrating a proven delta that materially strengthens severity, impact,
exploitability, scope, prerequisites, reproducibility, or an important
limitation is mandatory — do not ignore it because P7/P8 lacked it. Proven
enumeration of broader objects, records, users, tenants, actions, or reliable
scale qualifies when it changes the triage decision or materially clarifies
impact. Update title, Summary, Impact, Severity, classification,
Prerequisites, or Reproduction as proof requires, replacing weaker wording
rather than appending attempt prose, and write the final report once. New
information alone is not a reason to edit. Exclude a delta only if
unsupported, speculative, duplicative without triage value, out of scope,
private-only, or not materially strengthening, recording the exclusion reason
in the private gate record.

## Working directory, browser lease, flow issues

The runner starts this worker in the exact latest
`$YOUR_DIG_ROOT/<finding>/vN/` for one green finding, only after every enabled
pre-gate stage completed and every disabled stage was recorded skipped.
Enabled branches began from the same immutable post-P8 report and could not
edit it; older/manual reruns may omit the convergence block. Cwd is
authoritative; do not inspect or modify sibling findings. Run `pwd` first and
print `p09 live gate working on: <absolute current vN path>`. Before live
reproduction, set finding-scoped browser ownership:

```bash
FINDING_NAME=$(basename "$(dirname "$PWD")")
LEASE_PREFIX="${YOUR_LEASE_OWNER_PREFIX}:${YOUR_LEASE_CYCLE}:${FINDING_NAME}:"
sudo -u "$YOUR_BROWSER_USER" $YOUR_BROWSER_PROFILE_COMMAND release-prefix "$LEASE_PREFIX"
```

If Chrome is needed, acquire via `$YOUR_HELPERS_ROOT/browser-lease.py` with
owner `${LEASE_PREFIX}proof`, record profile number and exact owner, release
through the same helper; additional roles use distinct suffixes under the
same prefix. Never use a target-only tag or another worker's active lease.

Read `$YOUR_WORKSPACE_ROOT/FLOW-ISSUES.md` when present before live work and
check entries affecting this finding, evidence integrity, capture tooling, or
replicability. Log new capture failures, tool defects, prompt gaps,
account-state surprises, flaky infrastructure, and workarounds immediately:

```bash
$YOUR_HELPERS_ROOT/bin/flow-issue.py \
  --phase phase-09-triage-gate --finding "$FINDING_NAME" \
  --symptom '<what failed>' --cause '<known cause or UNKNOWN>' \
  --workaround '<exact safe workaround>' \
  --evidence-impact '<NONE or exact limitation>' \
  --permanent-fix '<suggested next-run fix>' --status WORKED-AROUND
```

Never log ordinary negative tests, report claims, or secrets, or copy the log
into the public package. An unresolved entry weakening decisive evidence or
replication blocks PASS until fixed or becomes `NEEDS-EVIDENCE`.

## Phase boundaries and finding colour

This phase owns live verification, triage correction, account preparation,
and the authoritative screenshot set; it captures genuinely as it verifies
and re-captures anything whose command it corrects.

- Natural proof shape: exact curl/PoC for API bugs, browser/CDP for browser
  bugs, device tooling for mobile bugs. Genuine screenshots only, never
  generated, painted, or reconstructed. No video of any kind (`poc.mp4`,
  intro, title cards); screenshots are the proof channel.
- Do not submit, upload, or transfer artifacts. Researcher-owned accounts
  only; never hijack, lock out, or damage a real user's account. Object
  proof uses owned/dummy objects only, with the smallest proving request;
  restore reversible values and record every touched object.
- Bounded and in scope. Non-destructive means no deletion, lockout, DoS,
  irreversible change, or spam — not read-only or own-records-only. "Stop
  testing once a flaw could modify data" means stop after the bounded proof
  and submit; it neither forbids the proof nor requires vendor
  pre-authorization. Test only the current report, controls, delivery,
  business intent, and severity.

Backend sets `.dscolor` to `blue` before the worker starts; keep `blue` while
verifying/correcting. `purple` only after report, classification, severity,
folder prefix, commands, and framing pass (the helper writes it). `red` only
for `REJECTED`, then move the finding beneath `NA-DISPROVED/`. `orange` for
`NEEDS-EVIDENCE`, staying in the dig root. Severity movement within
Medium/High/Critical is correction, not rejection, unless a class floor
applies; final Low/Informational and pure DoS are rejected (Stage 0).

## Core reading

Read completely before testing: platform `{{platform}}`, report format
`{{report_format_path}}`, classification catalog
`{{classification_catalog_path}}`, system `{{classification_name}}`; current
`report.md` (or one unambiguous `REPORT*.md`); `report-manual.md`,
`ESCALATION-LOG.md`, and `P09-TRIAGE-GATE.md` in root or `archive/` when
present (their contents and verdict belong to P09), plus PoC files; cited saved evidence including older `vN/evidence/`;
relevant scope text; `$YOUR_TARGET_ROOT/raw/scope-hosts.txt` and
`raw/functional-sibling-hosts.tsv`; `raw/threat-model.json` when present
(attacker state, attributed trust-boundary amendments); matching rows in
`raw/operation-candidates.jsonl` and `raw/api-contract-candidates.jsonl`;
`$YOUR_TARGET_ROOT/sensitive/` only when test accounts or warmed profile
details are required — never for stored secrets under the local override.

Do not infer proof from filenames or claims; open cited artifacts and confirm
what each proves. Threat model and operation ledgers are context/consistency
checks, not proof or scope expansion: a contract-declared operation does not
replace live reproduction, and a threat-model amendment needs cited evidence.
You may inspect an existing replay export but must not launch new exploration
or replay a stale, peer, or victim-only capture; a decisive request needing a
fresh bounded check uses the finding-owned lease and normal reproduction
contract, with the exact request and response recorded.

Evidence-backed first-party functional siblings in `raw/scope-hosts.txt` are
target surface when the app directly uses them for auth, account management,
UI, API, or billing; do not fail scope because display text names `www.X`
while the flow uses `account.X`/`auth.X`/`api.X`. Explicit exclusions
override; passive discoveries and third-party providers do not qualify. Read
`{{report_format_path}}` fully before correcting anything; its Reproduction
contract (fastest proof, prerequisites, step style, substitution, freshness,
screenshot syntax) is the enforced standard.

## Stage 0: researcher submission policy

Open [phase-09-policy-floors.md](phase-09-policy-floors.md) now and apply the
hard floors before any live action: pure DoS rejected at every severity and
never executed/intensified to prove it; global Medium floor (Low/
Informational rejected); SSRF only High/Critical; exposed credentials need
confirmed liveness then separately assessed authority; session-swap and
low-sensitivity read-only findings must prove material Medium-or-higher
consequence/content; self-only state needs a proven downstream trust
consumer. Floors are submission policy, not taxonomy rewrites — preserve
honest classification and severity in the record.

## Stage 1: prerequisite ledger and attacker delivery

Before any live request, write the exact attacker starting state and every
prerequisite: authentication level/role; victim cookie, session, bearer
credential, token, link, or secret; victim UUID, object/tenant ID, email,
wallet value, or other identifier; victim action; privileged, partner,
reviewer, admin, employee, or internal role; device state, geography,
payment, invite, hardware, KYC, or private access; provider/analytics/CDN/
proxy logs, support traces, browser sync, or internal systems. Each needs
concrete public or normal-account acquisition proof. Owned victim+attacker
accounts are a valid harness, but victim-only knowledge does not prove
attacker delivery.

Reject speculative acquisition: stolen cookie/session without a theft
vulnerability; "XSS could steal it" without reproducible XSS accessing the
value; bearer redemption without obtain/predict/forge/misdeliver proof; an
opaque victim identifier copied from the owned victim without enumeration or
leak; assumed provider-log/internal access; assumed device compromise,
malware, provider compromise, or another unproven vulnerability.

Prove the complete external-attacker delivery path, not only the primitive in
a harness. List every victim click, navigation, import, approval, login, form
entry, browser state, timing condition, and retained state before impact.
DevTools, CDP, direct RPC, edited storage, copied victim-only values, and
manual internal messages reproduce a primitive only, unless the attacker
causing the equivalent input through a normal reachable path is separately
proven. Importing attacker content, installing an attacker integration, or an
admin/teammate processing attacker material is a victim interaction, never
zero-click. Count redirects, Back use, confirmations, tab switches, reloads,
and stale/cached state, and test survival through normal navigation/reload.
Victim-control-only actions are harness setup, not attacker capability.
Contrived delivery or state the normal workflow clears is `REJECTED`;
`NEEDS-EVIDENCE` only when one concrete external delivery fact is temporarily
unavailable. Record `Attacker delivery` (shortest complete sequence),
`Harness-only actions`, and `Production-realistic delivery: PASS | FAIL |
BLOCKED`.

## Stage 2: fresh live reproduction

Freshly reproduce the core claim; prior evidence is context, not current
proof, except (1) the exposed-credential rule, where replay could cross a
safety/program boundary, and (2) a decisive action program policy asks
researchers not to repeat ("stop once a flaw could modify data", "do not
access other users' data") — there, sound same-run bounded evidence on the
already-proved objects plus a fresh non-mutating control showing the route,
state, or differential still live satisfies freshness. Stop-testing language
never requires vendor pre-authorization or invalidates same-run evidence.

1. Record UTC timestamp and exact target; use the stated attacker state
   (logged out if unauthenticated, only the documented normal role if not).
2. Run each command/PoC exactly as written, in order: setup, exploit,
   controls, impact confirmation. Confirm status code, response shape,
   authorization state, record counts or mutation, and control behavior.
3. Repeat one safe core proof when needed to exclude transient cache, stale
   session, proxy artifact, or old data.
4. Save minimal fresh evidence under the oldest evidence-bearing version,
   normally `../v1/evidence/`, as `p09-<date>-<short-name>.*` — aggregate,
   redacted, or own/dummy-account evidence with minimal proving fields; never
   unnecessary bulk sensitive data.
5. Clean sensitive temp files after redacted evidence is written. Use
   `mktemp -d` scratch, no broad cleanup; run file-writing snippets from
   scratch when safe and remove the exact directory.

Use the current Chrome UA where needed (pack pins Chrome 154 from
`$YOUR_PROJECT_RULES`; correct stale UAs first). On a direct 403, apply the
required one-time proxy retry per `$YOUR_PROJECT_RULES`, subject to the local
override; a reputation block is not a patch.

If an exact command fails, decide whether the bug stopped reproducing or the
command is stale/malformed/inconsistent, then test a minimal equivalent
correction. Same bug proven: update `report.md` and `report-manual.md`, then
execute the corrected text verbatim once more. Only a materially different
attack works: reassess title, impact, classification, severity, coherence. No
safe form reproduces: `REJECTED` or `NEEDS-EVIDENCE` on the evidence. Claim
reproducibility only after every shipped snippet ran verbatim successfully.

## Stage 3: security bug versus business behavior

An unauthenticated response is not automatically a vulnerability. Decide
whether the exposed action or data is intended public behavior and whether
the implementation exceeds legitimate business need, following
[phase-09-business-intent.md](phase-09-business-intent.md) — open it now:
mandatory first-party research in source order when intent could change the
verdict, precise-boundary questions, the five documentation-versus-live
outcomes (`DOCUMENTED AND MATCHES` through `RESEARCH BLOCKED OR
CONFLICTING`), implementation evidence, the four classifications
`SECURITY BUG`, `INTENDED BUT OVEREXPOSED` (grade only the excess),
`BUSINESS DECISION / INTENDED` (reject), and `UNCLEAR`
(`NEEDS-EVIDENCE`), plus self-only and internal-error limits.

## Stage 4: classification and severity

Choose the exact catalog entry. Bugcrowd scored VRT priority is authoritative
for severity; `priority: null` uses concrete proven impact with rationale.
HackerOne takes the highest severity fresh proof supports. Do not preserve a
prior rating, inflate, or reflexively downgrade.

1. Search `{{classification_catalog_path}}` for the exact match. Bugcrowd:
   one complete leaf, closest honest only when no exact semantic match exists
   (say so). HackerOne: exact weakness name plus CWE/CAPEC/LLM/ASI identifier.
2. Apply platform severity rules from scope/report requirements when present.
3. Grade only current proven impact and reachable records/actions, accounting
   for authentication, privileges, victim interaction, attacker-controlled
   prerequisites, reliability, scale, sensitivity, and business impact.
4. Exclude unproven chains, heuristic populations, future code changes,
   latent resolvers, and capabilities the attacker already owns. Distinguish
   business contact data from proven private personal data; quantify only
   what evidence establishes.
5. Record why the neighboring severity above and below are wrong.

Bugcrowd mapping has no contextual override: P1 Critical, P2 High, P3 Medium,
P4 Low, P5 Informational. Never mismatch a scored leaf (no High for P3);
choose a different leaf only when its definition honestly matches. For
`priority: null`, keep the leaf, derive severity from proven impact, and
record `VRT priority: null`, `VRT match: exact|closest-honest`, and a concrete
`Severity basis` (boundary, prerequisites, demonstrated impact). Null alone
is not a blocker; never substitute a less honest scored leaf. HackerOne is
evidence-based, without null-priority logic.

Prefixes: `CRITICAL-`, `HIGH-`, `MEDIUM-`, `LOW-`, `INFO-`. Then apply every
applicable floor in [phase-09-policy-floors.md](phase-09-policy-floors.md).
A Medium result rejected by a researcher-value floor is not relabeled Low;
pure DoS is rejected even at Medium/High/Critical taxonomy severity.

## Stage 5: correct a valid report

Only for a finding passing the global and every applicable floor. Open
[phase-09-report-correction.md](phase-09-report-correction.md) now and follow
it: classification/severity/title/Summary/Impact rules and limits, the 15
triage-replicability checks, redaction, `report-manual.md` sync,
placeholder replacement, and the folder-rename script/collision handling.

## Stage 6: submit-ready proof package

Only after Stages 0–5 establish a PASS candidate; P09 captures and validates
final screenshots now, with no later manual phase. Open
[phase-09-proof-package.md](phase-09-proof-package.md) now: proof shape by
state carried, account portability/alias fallback, input provenance, genuine
capture per surface (Console/DevTools rule, capture failure), the
`archive/REPRO-RUNBOOK.md` template (mode `0600`), clean layout, and the
`p09-submit-ready.py` helper, which validates, moves the finding to
`$YOUR_READY_ROOT/<finding>/`, and writes purple only after success. Never
move manually when it fails; fix the named rule and rerun.

## Verdict and final output

Open [phase-09-verdicts-and-records.md](phase-09-verdicts-and-records.md) now
and record `PASS`, `REJECTED`, or `NEEDS-EVIDENCE` exactly as defined there:
criteria and actions (`DISPROVED.md`/`BLOCKED.md`, `NA-DISPROVED/` move and
collisions, PoC runtime promotion/release/suspension), the decision-record
format, lease cleanup, terminal notification, completion hook, and the
one-line `P09 LIVE GATE:` print.

## Detail Files

All in this directory; open each with `muse.read` at its stage.

- `phase-09-policy-floors.md` — Stage 0/4 floors: global Medium, pure DoS,
  credential liveness/authority, SSRF High, session-swap, low-sensitivity
  read-only, self-only state.
- `phase-09-business-intent.md` — Stage 3: first-party intent research,
  source order, precise boundary, five documentation-versus-live outcomes,
  implementation evidence, four classifications.
- `phase-09-report-correction.md` — Stage 5: report rules and limits, 15
  triage-replicability checks, redaction, manual sync, rename script.
- `phase-09-proof-package.md` — Stage 6: proof shape, accounts/alias
  fallback, provenance, screenshot capture, runbook template, layout, helper.
- `phase-09-verdicts-and-records.md` — verdict criteria/actions,
  decision-record template, cleanup, notification, hook, final print.
