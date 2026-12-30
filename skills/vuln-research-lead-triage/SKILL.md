---
name: vuln-research-lead-triage
description: Use only for the non-duplicate delta from skraft9/vulnerability-research: one lead file per hypothesis with status/reopen condition, independent steering challenge for clean or stalled surfaces, and four-beat baseline proof. For general methodology use bb-methodology, for finding validation use triage-validation, and for report writing use report-writing or the workspace report guide.
---

# Lead Lifecycle, Steering, and Four-Beat Proof

Markdown-only adaptation written 2026-12-24 from concepts in `skraft9/vulnerability-research` commit `ca63feed9b54bb13fb6603fd93711534fea4aa78`.

Duplicate parts were deliberately skipped after user instruction: general hunting methodology already lives in `bb-methodology`, validation gates in `triage-validation`, report templates/tone/CVSS in `report-writing`, and the local bounded-submit/safety playbook in `bug_bounty_hunt`. This skill keeps only the workflow delta that was not already covered as a unit.

Excluded upstream parts: `install.sh`, Claude Code hook/settings and agent roster, `recon.sh`, `ffuf_recon.sh`, `victim_monitor.py`, and wholesale payload cheatsheets. Never install or run them as part of this skill. If a future task needs one executable part, audit that exact file again and ask the user first.

## Safety override

Standing user rules and program rules win. In-scope assets only, user's own dummy accounts/objects/tokens or local lab, inert markers, minimum proof, no real-user data/funds, no brute force/DDoS/aggressive scanning/enumeration, no secret sharing with other models/agents, and no submit/signup/login/install/transaction for anyone without related explicit approval. AI output is a hypothesis, never proof.

Agent plenger2, Hermes, Laxgate/subq, DeepSeek, or another model may provide steering/triage cross-checks without secrets or contact data. Their input is not a decision; kal's approval/priority govern plenger2 and the user's decision is final for the user's work.

## Lead file lifecycle

Create one lead file when a concrete hypothesis exists, before proof. Use `templates/lead.md`.

- Decision summary under 35 words: what it is, where it stands, next action.
- Status is one of `open`, `confirmed`, `ready`, `submitted`, `parked`, or `killed`.
- Record program, exact in-scope asset, date/version verified, actor/role, severity estimate, one-line impact, claim, root-cause hypothesis, evidence, negative controls, sibling results, dedup, verdicts, hand-off, and dated append-only pipeline log.
- `open -> confirmed` only after independent triage accepts validity and reproduction is captured.
- `confirmed -> ready` only after a pre-ship audit by someone who did not draft the package.
- `ready -> submitted` only after a human actually submits and proof of landing exists. A draft, click, or queued request is not submission.
- `parked` and `killed` leads are never deleted; each states the exact reopen condition.
- A failed retest moves `confirmed` or `ready` back to `open`.
- Drain actionable open leads before opening an unrelated target. At most two active hunter threads per target.

## Role separation

The claimant never approves its own claim.

- Hunter opens leads and records evidence/negatives.
- Triage reviewer checks scope, proof, privilege floor, impact ceiling, and duplicate risk; use `triage-validation` for the detailed gate.
- Steering reviewer challenges overclaims and premature clean verdicts.
- Report drafter packages confirmed leads only; use `report-writing` and the workspace report guide.
- Human decides KYC, severity disputes, submission, disclosure, and external contact.

## Four-beat proof

For access-control, export, token, invite, derived-view, and stored-rendering leads, capture the smallest safe version of:

1. **Baseline denied:** legitimate path refuses non-owner, lower role, revoked invitee/token, or anonymous session.
2. **Flaw allowed:** one controlled request returns or changes only the user's inert marker.
3. **Payoff:** exact boundary crossed and minimum data/action obtained.
4. **Still denied:** legitimate/post-revoke path still refuses, ruling out active share, cache, or normal permission.

Use A owner, B non-owner, C intended invitee/third account, and anonymous where relevant. Public objects/rows, identifiers/display names alone, scanner output, headers, and errors are not impact.

Async export needs authorization before job creation and at download/delivery. Test dataset, draft, view, revision, attachment, export, metadata, story, and derived-view siblings separately; never claim a sibling without its own proof.

OAuth/API tokens: compare registered, requested, displayed/consented, and actually enforced scope. Do not claim sensitive-scope impact without a proving route. Revoke tests use only dummy tokens and one post-revoke request.

Stored values: follow create, store, share/invite, render, validation error, revision/comment/approval, attachment headers, export, and revoke with inert markers and no cookie/token exfiltration.

## Steering gate

Use when a hunt stalls, a surface is about to close clean, or a candidate looks too easy.

Return either:

- `KEEP HUNTING` with three to five concrete angles, each naming actor, object, endpoint/flow, smallest safe request, win signal, and kill signal; or
- `CLOSURE CONFIRMED` with what was tested, what was not tested, and the reopen condition.

Challenge static-only confidence, UI-only checks, one-encoding tests, untested async jobs, untested revoke/downgrade, and sibling endpoints sharing an implementation pattern. Scanner volume is not a named experiment.

## Tyler/Socrata leads

Scope only `opendata.test-socrata.com` and `opendata-demo.test-socrata.com` in the verified testing window unless a fresh brief says otherwise.

1. TY1 H1 private draft/dataset A/B/C/anonymous negative control and invitee revoke.
2. TY2 H2 attachment/export async job and download authorization before/after revoke.
3. TY2B token scope/enforcement and derived view from private parent after revoke.
4. TY3 metadata/revision/comment/approval boundary and stored marker.
5. TY4 story from private draft, share downgrade/revoke stale access, stored rendering.

Draft only if a candidate survives triage; IDV is required before Tyler submission.
