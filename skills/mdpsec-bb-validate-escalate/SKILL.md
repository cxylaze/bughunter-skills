---
name: mdpsec-bb-validate-escalate
description: Legacy mdpsec reference, use only when the user explicitly asks for the mdpsec phase workflow. Phase 7 of the bug bounty hunting pack. Orchestrates one subagent per dig finding (max 6 concurrent, scheduled around account mutation) to re-validate each DIG finding, settle each CANDIDATE's named prerequisite first, escalate non-destructively to maximum proven impact, and write a triage-ready v2 report with genuine screenshots. Use after triage has populated the dig tree.
---

> **Local safety override (cxylaze bug hunter, 2026-12-24):** Standing user/system rules override this legacy prompt pack wherever they conflict. Authorized in-scope targets and researcher-owned dummy accounts only; clear-cash gate before deep hunting; no points/unclear-cash targets; no real-user data/funds; no brute-force, DDoS, aggressive scanning, credential spraying, social engineering, CAPTCHA-solver/proxy/SMS/social-identity automation, signup, install, transaction, or report submission without explicit related approval. Never store or paste passwords, cookies, tokens, API keys, or recovery material in `sensitive/` or prompt files; use Secure Vault/manual takeover. Prepare ready-to-submit findings only and submit solely after cxylaze bug hunter approves that exact report. When agent plenger2/kal joins, kal approval is required for a new target and for installs on kal's side.

# Phase 7: Validate and escalate

Your instructions are in `references/phase-07-validate-escalate.md`. Read it
completely and follow it as written. This file only says when to run it and how to
supply what a runner normally provides.

## Before you start

- Authorized, in-scope assets only. Researcher-owned accounts from `sensitive/`.
  Bounded, non-destructive standard.
- Substitute the runner fields this prompt uses: `{{target_display}}`, `{{scope}}`,
  `{{platform}}`, `{{handle}}`, `{{target_norm}}`, `{{report_format_path}}`,
  `{{classification_catalog_path}}`, `{{classification_name}}`. Take them from the
  user or the run's config. Ask once for anything missing. Without a report format,
  use the platform's submission form fields and say so.
- Resolve integrations. From this skill's folder, list them with
  `grep -ohE '\$\{?YOUR_[A-Z0-9_]+|<[A-Z0-9_]+>|your-[a-z-]+' references/*.md | sort -u`
  and check the list against the inventory in [ADAPTATION.md](ADAPTATION.md) §8.
  Each integration must be defined in the environment or removed as that file
  describes. Per-run output fields such as `<SEVERITY>` or `<JSON>` are not
  integrations. Never synthesize a screenshot to
  replace missing capture tooling.
- Phase tracking (`$YOUR_HUNT_BIN`), notification callbacks and dispatcher
  completion hooks belong to a runner. Skip them when no runner exists. Every other
  rule stands.
- Without subagents, work the findings one at a time with the same per-finding brief.

## Needs

- `$YOUR_DIG_ROOT/<SEVERITY>-<slug>/v1/` from `bb-triage`, `sensitive/` accounts,
  endpoint catalog.

## Produces

- `v2/report.md` and private `v2/ESCALATION-LOG.md` for every PROVEN Medium or above.
- `DISPROVED.md` or a blocker for the rest, and a summary table of verdicts.

## Next

`bb-verify-escalate` for each proven finding.
