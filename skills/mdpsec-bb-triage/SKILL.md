---
name: mdpsec-bb-triage
description: Legacy mdpsec reference, use only when the user explicitly asks for the mdpsec phase workflow. Phase 6 of the bug bounty hunting pack. Strict first-line triage of every unprefixed REPORT-*.md a hunt produced. Applies the So-What test and the prerequisite-resolution gate, dedupes on root cause, recovers stray findings from hunt logs, classifies each report DIG, CANDIDATE, NA or MERGED, and copies pursued findings into the dig tree. Use after hunting phases finish. Not new hunting. For a submit decision on one report, use bb-triage-gate.
---

> **Local safety override (cxylaze bug hunter, 2026-12-24):** Standing user/system rules override this legacy prompt pack wherever they conflict. Authorized in-scope targets and researcher-owned dummy accounts only; clear-cash gate before deep hunting; no points/unclear-cash targets; no real-user data/funds; no brute-force, DDoS, aggressive scanning, credential spraying, social engineering, CAPTCHA-solver/proxy/SMS/social-identity automation, signup, install, transaction, or report submission without explicit related approval. Never store or paste passwords, cookies, tokens, API keys, or recovery material in `sensitive/` or prompt files; use Secure Vault/manual takeover. Prepare ready-to-submit findings only and submit solely after cxylaze bug hunter approves that exact report. When agent plenger2/kal joins, kal approval is required for a new target and for installs on kal's side.

# Phase 6: Triage and dedupe

Your instructions are in `references/phase-06-triage.md`. Read it completely and
follow it as written. This file only says when to run it and how to supply what a
runner normally provides.

## Before you start

- Authorized programs only. No new testing and nothing destructive. Never delete a
  report. Out-of-scope reports are classified `NA`, not skipped.
- Substitute the runner fields this prompt uses: `{{target_display}}`, `{{scope}}`,
  `{{platform}}`, `{{handle}}`, `{{target_norm}}`. Take them from the user or the
  run's scope file. Ask once for anything missing.
- Resolve integrations. From this skill's folder, list them with
  `grep -ohE '\$\{?YOUR_[A-Z0-9_]+|<[A-Z0-9_]+>|your-[a-z-]+' references/*.md | sort -u`
  and check the list against the inventory in [ADAPTATION.md](ADAPTATION.md) §8.
  Each integration must be defined in the environment or removed as that file
  describes. Per-run output fields such as `<SEVERITY>` or `<JSON>` are not
  integrations. `$YOUR_DIG_ROOT` is required.
- Phase tracking (`$YOUR_HUNT_BIN`), notification callbacks and dispatcher
  completion hooks belong to a runner. Skip them when no runner exists. Every other
  rule stands.

## Needs

- `reports/` (and phase report roots), `hunt/` phase logs, program scope,
  `raw/scope-hosts.txt`.

## Produces

- A `<!-- TRIAGE -->` block on every processed report and its DIG / CANDIDATE / NA /
  MERGED disposition. Never deletes a report.
- `$YOUR_DIG_ROOT/<SEVERITY>-<slug>/v1/` for every DIG and CANDIDATE.

Idempotent: a rerun touches only unprefixed `REPORT-*` files.

## Next

`bb-validate-escalate`.
