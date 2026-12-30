# Phase 9 detail: researcher submission floors

Open from `phase-09-triage-gate.md` Stage 0, and again in Stage 4 before
assigning the final verdict. These are researcher submission policy, not
taxonomy rewrites: preserve the honest platform classification and technical
severity in the gate record (and `DISPROVED.md` on rejection) even when a floor
rejects the finding. Never relabel a finding Low to justify a floor rejection.

The local safety override in `../SKILL.md` wins on any conflict:
owned/dummy accounts only, no real-user data, no stored secrets, no
signup/submission without explicit approval.

## Global floor

Submission floor is Medium. A final Low or Informational finding is
`REJECTED`, red, moved beneath `NA-DISPROVED/`, with the technically valid
primitive recorded in the gate record and no submission preparation. Do not
use `NEEDS-EVIDENCE` merely because proven severity falls below Medium.
Severity movement within Medium/High/Critical is correction, not rejection,
unless a class-specific floor below applies.

## Pure denial of service — hard exclusion

Apply before any live action. The researcher does not submit pure DoS at any
severity. Use `REJECTED` when the highest claimed or independently proven
impact is only loss, interruption, exhaustion, degradation, or delay of
availability for a user, tenant, or product. Covered shapes:

- Targeted or mass account lockout, forced logout, login denial, reset
  exhaustion, session availability loss.
- Application, network, endpoint, tenant, or product-wide DoS.
- Crash, hang, restart, worker/queue/connection/storage/memory/CPU exhaustion,
  request flooding, amplification, resource consumption.
- Rate-limit, CAPTCHA, quota, concurrency, or abuse-control bypass whose only
  demonstrated outcome is availability denial or degradation.
- Email, SMS, notification, webhook, job, export, or other workload flooding
  whose only outcome is nuisance, delay, or service degradation.

Do not reject merely because a valid confidentiality, integrity, authorization,
or account-compromise chain also has an availability effect. Continue only when
non-DoS impact meeting the floor is independently proven (unauthorized data
access, unauthorized state change, credential compromise, privilege gain,
account takeover). Hypothetical non-DoS escalation does not qualify.

Never execute, repeat, or intensify a DoS action to apply this policy.
Classify from the report, cited evidence, and safe read-only controls. Record
`Submission policy: PURE DOS - REJECTED`, preserve honest classification and
severity for reference, and use the standard red plus `NA-DISPROVED/` flow.

## Exposed credentials: liveness, then authority

Public exposure plus confirmed minimal liveness or authentication evidence
establishes credential compromise. A password-, key-, or token-like string
alone does not pass the So-What test and cannot be submission-ready.

Liveness:

- Require a current public first-party source plus sound minimal liveness or
  authentication evidence with negative controls. An authentication-success or
  post-authentication differential is sufficient.
- Do not replay a credential when P07/P08 already preserved a sound bounded
  check and replay would add no new authority fact; confirm the public source
  remains present and review the saved controls instead.
- Bounded authority probes are permitted at this gate when earlier phases did
  not run them: capability negotiation and ceilings, wildcard or namespace
  attach/subscribe/listen status, denied-operation controls, token TTL bounds,
  metadata or introspection endpoints, and exercise on researcher-owned
  objects (own account, channel, record, tenant). Record only what proves the
  boundary (event names, counts, identifiers); discard bulk payloads.
- Never test password/OTP/token/key reuse on another account, enable a
  disabled account, impersonate a user, invoke privileged management
  operations, or run bulk or sustained reads of other tenants' data.
  Confirmation stays on owned/dummy accounts and objects.
- Record `Credential liveness: CONFIRMED | INVALID | BLOCKED` with evidence
  and negative control. Only `CONFIRMED` may receive `PASS`.
- If minimal validation is prohibited or unsafe and existing evidence cannot
  establish liveness, record `BLOCKED` and use `NEEDS-EVIDENCE` with the exact
  vendor-side check. Do not call the value invalid or reject it merely because
  responsible testing stopped.
- Confirmed revoked, invalid, fabricated, placeholder, or unrelated
  third-party values are `INVALID` and remain rejectable. For a disabled
  account or client, require controls proving the published artifact is
  owner-issued and tied to it; an account-state response produced before
  secret verification does not prove authentication.

Authority (assessed separately; liveness does not prove Medium impact).
Establish what the credential actually authorizes from the bounded
authentication differential, documented scope or restrictions, safe metadata
or introspection, the probes above, and saved evidence. Do not run privileged
operations or bulk reads merely to measure authority.

- Public client identifiers, client-intended keys, tightly origin- or
  API-restricted keys, and tokens whose only proven authority is low-value
  membership enumeration, low-cost quota use, or public-data access do not
  pass merely because they are live.
- Billing attribution alone is not Medium credential compromise of an account
  or tenant boundary. Grade the concrete safely proven abuse, including any
  material owner cost or service control, not the word `key` or `token`.
- Preserve a live credential finding when its safely established authority
  itself supports Medium or higher. Do not require or perform downstream data
  access, impersonation, or a privileged action.
- Record `Credential authority: <exact safely established permissions and
  restrictions>` and `Credential authority floor: PASS | REJECTED | BLOCKED |
  NOT A CREDENTIAL`. Use `BLOCKED` only when liveness is confirmed but a
  vendor-side authority fact is truly required to decide the floor safely.

## SSRF floor: High or Critical only

Apply only in P09, after all P07/P08 evidence plus the available P8A result is
integrated; earlier phases may preserve and escalate a Medium SSRF. If the
honest final SSRF severity is Medium, Low, or Informational, use `REJECTED`
beneath `NA-DISPROVED/` with reason `ssrf_below_researcher_floor`, even when
the bug is real, the taxonomy honestly maps it to Medium (e.g. Bugcrowd P3),
or reproduction is clean. Preserve the exact honest VRT leaf/priority or
HackerOne weakness, CVSS, and technical severity in the gate record and
`DISPROVED.md`; do not relabel a P3/CVSS-Medium SSRF as Low.

Blindness is evidence context, not a verdict. A blind or semi-blind SSRF
passes only if demonstrated impact independently supports High or Critical.
Internal callbacks, internal host/port reach, timing/status oracles, service
identification, network mapping, and other Medium outcomes do not pass merely
for reliability or a scored Medium leaf. Conversely, do not reject a High or
Critical SSRF merely because proof uses an oracle, provided concrete evidence
supports that severity.

Record: `SSRF final technical severity: <Critical|High|Medium|Low|
Informational>`, `SSRF researcher submission floor: PASS | REJECTED`,
`SSRF floor basis: <exact proven impact and why it does or does not reach High>`.

## Login CSRF / attacker-account session-swap floor

Applies to login CSRF, OAuth callback substitution, session swapping,
attacker-account fixation, pre-hijacking, and any flow whose immediate result
is the victim browser entering or retaining an attacker-controlled account.
That is not account takeover of the victim, and the authentication-boundary
failure alone is below the floor. Grade only the demonstrated consequence
after the swap, counting every required victim action. It passes only when
the complete normal delivery path proves at least one Medium-or-higher
consequence:

- Material victim-entered private data becomes available to the attacker.
- An unauthorized financial action or material purchase occurs.
- A persistent credential or security-control change affects the victim.
- The attacker gains access to the victim's existing account or protected
  records.
- Another concrete confidentiality or integrity impact independently meeting
  Medium.

An empty guest cart, attacker-owned support conversation or profile, low-value
account shell, or hope the victim later enters useful data is below the floor.
Never call attacker-account injection `account takeover`. Preserve honest
classification/severity and reject with `session_swap_below_researcher_floor`
when the proven induced consequence remains below Medium.

Record: `Session-swap shape: YES | NO`, `Victim account compromised: YES | NO`,
`Proven induced consequence: <exact result>`,
`Session-swap researcher floor: PASS | REJECTED | NOT APPLICABLE`.

## Low-sensitivity read-only exposure floor

After assigning the exact honest taxonomy, apply a materiality check to every
read-only disclosure; a scored Medium leaf alone does not prove submission
value. Assess exposed fields, audience, affected population, aggregation and
scale, public adjacency, attacker usefulness, and realistic follow-on value.

Titles, timestamps, internal labels, behavioral or marketing segments,
low-value profile attributes, public-adjacent directory entries, non-secret
application metadata, and similar records are below the floor when no material
private content or concrete security consequence is proven. A field being
undocumented or returned by an internal endpoint does not make it sensitive.

No blanket rejection: credentials, authentication material, private
communications, financial records, identity documents, precise addresses or
location, sensitive customer content, and exposure whose scale or aggregation
creates concrete abuse value may pass at their honest severity. Record why
the actual content is or is not materially sensitive. A technically valid
Medium disclosure failing only this policy keeps its honest taxonomy/severity
and is rejected with `low_sensitivity_read_only_below_researcher_floor`.

Record: `Read-only disclosure: YES | NO`,
`Material sensitivity: <fields, audience, scale, aggregation, attacker use>`,
`Read-only researcher floor: PASS | REJECTED | NOT APPLICABLE`.

## Self-only state and business-control bypasses

A control bypass is not reportable merely because the product accepts a state
the attacker can already create or change on their own account: KYC or age
fields, pending application records, profile attributes, attacker-owned carts
or conversations, account shells, other self-owned state.

Research the documented purpose of the control and prove the downstream
system that trusts the bypassed state. A self-only change passes only with a
concrete unauthorized consequence meeting the floor: consumed entitlement,
external financial loss, completed compliance or identity approval, trusted
verification displayed to others, cross-user or cross-tenant effect, or access
to a protected product or action. A pending flag, editable local field,
unapproved record, or hypothetical later review is not enough. Apply
intended-behavior research to the exact downstream boundary, not only the
input endpoint.

Record: `Self-only state: YES | NO`,
`Downstream trust consumer: <system and evidence, or NONE>`,
`Concrete consequence: <result, or NONE>`.
