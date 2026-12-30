# Phase 9 detail: security bug versus business behavior (Stage 3)

Open from `phase-09-triage-gate.md` Stage 3. The research below is mandatory
whenever an intended-behavior judgment could change verdict, severity,
classification, or claimed scope.

An unauthenticated response is not automatically a vulnerability. Determine
whether the exposed action or data is intended public product behavior and
whether the implementation exceeds legitimate business need.

When an intended-behavior judgment could change verdict, severity,
classification, or claimed affected scope, targeted public web research is
mandatory before deciding. Do not infer product intent from the report,
endpoint name, common practice, product category, or personal intuition.
Search the current product and the exact feature, object, role, action,
endpoint concept, and exposed field names where useful. Check authoritative
sources in this order:

1. Current program policy, scope notes, known issues, explicit accepted or
   excluded behavior.
2. Official product documentation, help center, API or developer
   documentation, role and permission guides, feature pages, pricing or plan
   descriptions, privacy material, relevant release notes.
3. The official public UI and normal documented workflow, tested with
   researcher-owned accounts at the relevant role or plan.
4. First-party client behavior, labels, access prompts, authentication
   directives, and sibling endpoint controls.
5. Only as supporting context, first-party staff statements or reputable
   third-party descriptions; these cannot override current program policy,
   current first-party documentation, or live controls.

Prefer current first-party sources. Record every material source in
`P09-TRIAGE-GATE.md` with URL, page title, access date, exact quoted or
closely paraphrased statement, and what it establishes; save a bounded copy or
screenshot in private evidence when the source is decisive or likely to
change. Open and read the source itself — search-result snippets alone are
not evidence.

Research the precise boundary, not merely whether the feature exists: which
actor or role may perform the action, which records and fields are
intentionally visible, expected audience, object state, plan or tenant
boundary, scale or pagination, and any consent or sharing prerequisite.
Documentation advertising a public directory, sharing feature, API, or action
proves only that documented subset; it does not authorize hidden records,
extra fields, bulk enumeration, another tenant's objects, inactive entries,
internal identifiers, write access, or bypass of documented roles and
consent. Conversely, lack of documentation alone does not prove a
vulnerability.

Compare documentation, UI, and live behavior directly:

- `DOCUMENTED AND MATCHES`: same actor, role, data or action, audience,
  scope, and scale. Supports `BUSINESS DECISION / INTENDED` only when no
  meaningful security excess remains.
- `DOCUMENTED BUT EXCEEDED`: a public purpose exists, but live behavior
  crosses a field, record, role, tenant, state, consent, write, or scale
  boundary. Classify `INTENDED BUT OVEREXPOSED` or `SECURITY BUG` on the
  proven excess.
- `CONTRADICTED BY FIRST-PARTY MATERIAL`: live behavior conflicts with
  documented permissions, privacy promise, UI access control, or stated
  workflow. Strong boundary evidence; grade the concrete proven impact.
- `NOT DOCUMENTED`: intent unproven. Use live role controls and product
  context, but do not call behavior intended merely because no prohibition
  was found.
- `RESEARCH BLOCKED OR CONFLICTING`: one material intent fact cannot be
  resolved after bounded research; use `UNCLEAR` and `NEEDS-EVIDENCE`, naming
  the exact fact and vendor answer required. Vendor silence is not a
  conflicting signal: when the live mechanic itself proves the excess (a write
  persisted onto a pre-existing object the caller never owned, fields returned
  that the caller never supplied, an action available below its documented
  role), classify `DOCUMENTED BUT EXCEEDED` or `SECURITY BUG` and state the
  intent inference in the report instead of parking the finding `UNCLEAR`.
  Reserve `UNCLEAR` for genuinely contradictory first-party material.

Marketing language or a generic Terms of Service clause does not erase a
concrete authorization boundary, and one stale page does not override the
current live UI and newer official documentation. When first-party sources
conflict, prefer the most specific and current source, record the conflict,
and use `UNCLEAR` if it remains verdict-material.

Also check implementation evidence: official public UI and documented public
workflow; client bundle usage and fields the public flow actually requires;
official public API, directory, store locator, documentation, or partner
listing; program policy and explicit accepted behavior; authentication
directives and sibling endpoint controls; curated public fields versus
internal-only fields; data minimization, bulk enumeration, hidden records,
billing fields, internal IDs, operational emails, inactive/test entries, or
sensitive state; whether the response enables unauthorized read/write beyond
the intended role; and whether the control request proves a genuine boundary,
not input validation or a null-session crash.

Classify honestly: `SECURITY BUG` (live behavior crosses an authorization,
confidentiality, integrity, or trust boundary beyond legitimate public need);
`INTENDED BUT OVEREXPOSED` (public function exists but the live response
exposes materially more records, fields, scale, or actions than the business
purpose needs — still a valid security bug, grade only the excess);
`BUSINESS DECISION / INTENDED` (same records, fields, action, and scale
intentionally public or authorized, no meaningful excess — reject);
`UNCLEAR` (one concrete business-intent or scope fact unavailable —
`NEEDS-EVIDENCE`, not speculation).

Self-only state and business-control bypasses are judged by the floor in
[phase-09-policy-floors.md](phase-09-policy-floors.md): prove the downstream
system that trusts the bypassed state and a concrete consequence, or it does
not pass. Internal errors alone are not proof of missing authorization or
current data exposure; future refactor risk, best-practice hardening, or a
hypothetical sensitive response cannot increase current severity.

