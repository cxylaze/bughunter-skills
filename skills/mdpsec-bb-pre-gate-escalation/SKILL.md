---
name: mdpsec-bb-pre-gate-escalation
description: Legacy mdpsec reference, use only when the user explicitly asks for the mdpsec phase workflow. Phase 8a of the bug bounty hunting pack. One independent, read-only escalation pass over a verified report before the triage gate. Never edits the report. Tests missed non-destructive angles that could raise severity or scope and writes a private assessment plus a structured JSON result for the gate to integrate. Use after verify-escalate when a second independent escalation opinion is wanted.
---

> **Local safety override (cxylaze bug hunter, 2026-12-24):** Standing user/system rules override this legacy prompt pack wherever they conflict. Authorized in-scope targets and researcher-owned dummy accounts only; clear-cash gate before deep hunting; no points/unclear-cash targets; no real-user data/funds; no brute-force, DDoS, aggressive scanning, credential spraying, social engineering, CAPTCHA-solver/proxy/SMS/social-identity automation, signup, install, transaction, or report submission without explicit related approval. Never store or paste passwords, cookies, tokens, API keys, or recovery material in `sensitive/` or prompt files; use Secure Vault/manual takeover. Prepare ready-to-submit findings only and submit solely after cxylaze bug hunter approves that exact report. When agent plenger2/kal joins, kal approval is required for a new target and for installs on kal's side.

# Phase 8a: Independent pre-gate escalation

Your instructions are in `references/phase-08a-independent-escalation.md`. Read it
completely and follow it as written. This file only says when to run it and how to
supply what a runner normally provides.

## Before you start

- Run inside the finding's latest version folder. `report.md` is immutable here.
- Authorized, in-scope assets only. Researcher-owned accounts only.
- Supply the paths a runner normally sets. Without a runner, before any work:
  - `YOUR_PRE_GATE_OUTPUT_ROOT=archive/pre-gate-escalations/<UTC timestamp>/`
  - `YOUR_PRE_GATE_ASSESSMENT_PATH=$YOUR_PRE_GATE_OUTPUT_ROOT/assessment.md`
  - `YOUR_PRE_GATE_RESULT_PATH=$YOUR_PRE_GATE_OUTPUT_ROOT/result.json`
  - `YOUR_PRE_GATE_REPORT_SHA256=` the current `sha256sum report.md`, also saved
    as `$YOUR_PRE_GATE_OUTPUT_ROOT/report.sha256` so the gate can check it
  - `YOUR_PRE_GATE_BROWSER_OWNER=` any owner label unique to this pass
- Resolve the other integrations. From this skill's folder, list them with
  `grep -ohE '\$\{?YOUR_[A-Z0-9_]+|<[A-Z0-9_]+>|your-[a-z-]+' references/*.md | sort -u`
  and check the list against the inventory in [ADAPTATION.md](ADAPTATION.md) §8.
  Each integration must be defined in the environment or removed as that file
  describes.
- Skip the dispatcher completion hook when no runner exists.

## Needs

- A verified `vN/report.md` and its official evidence.

## Produces

- `assessment.md`, `report.sha256` and `result.json` (`revise | no_revision |
  blocked`) with `tested_angles`, `report_delta` and `cleanup`, under
  `archive/pre-gate-escalations/<timestamp>/`. `bb-triage-gate` picks up the
  newest valid `result.json` there.

## Next

`bb-triage-gate`.
