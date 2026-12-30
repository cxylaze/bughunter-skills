---
name: mdpsec-bb-closeout
description: Legacy mdpsec reference, use only when the user explicitly asks for the mdpsec phase workflow. Phase 3 of the bug bounty hunting pack. Audits sweep coverage against the class matrix, checks that sweep reports are well-formed, confirms or reruns the chaining stage, writes RECON-NOTES.md and the close-out ledger for later goal cycles, and releases browser profiles and listeners. Use right after the sweep. Does not hunt and does not triage.
---

> **Local safety override (cxylaze bug hunter, 2026-12-24):** Standing user/system rules override this legacy prompt pack wherever they conflict. Authorized in-scope targets and researcher-owned dummy accounts only; clear-cash gate before deep hunting; no points/unclear-cash targets; no real-user data/funds; no brute-force, DDoS, aggressive scanning, credential spraying, social engineering, CAPTCHA-solver/proxy/SMS/social-identity automation, signup, install, transaction, or report submission without explicit related approval. Never store or paste passwords, cookies, tokens, API keys, or recovery material in `sensitive/` or prompt files; use Secure Vault/manual takeover. Prepare ready-to-submit findings only and submit solely after cxylaze bug hunter approves that exact report. When agent plenger2/kal joins, kal approval is required for a new target and for installs on kal's side.

# Phase 3: Close-out

Your instructions are in `references/phase-03-closeout.md`. Read it completely and
follow it as written. This file only says when to run it and how to supply what a
runner normally provides.

## Before you start

- Authorized, in-scope assets only. No new testing and nothing destructive. Cleanup
  stops or releases only what this run owns.
- Substitute the runner fields this prompt uses: `{{target}}`, `{{scope}}`,
  `{{platform}}`, `{{handle}}`, `{{target_norm}}`. Take them from the user or the
  run's scope file. Ask once for anything missing.
- Resolve integrations. From this skill's folder, list them with
  `grep -ohE '\$\{?YOUR_[A-Z0-9_]+|<[A-Z0-9_]+>|your-[a-z-]+' references/*.md | sort -u`
  and check the list against the inventory in [ADAPTATION.md](ADAPTATION.md) §8.
  Each integration must be defined in the environment or removed as that file
  describes. Per-run output fields such as `<SEVERITY>` or `<JSON>` are not
  integrations.
- Phase tracking (`$YOUR_HUNT_BIN`), notification callbacks and dispatcher
  completion hooks belong to a runner. Skip them when no runner exists. Every other
  rule stands.

## Needs

- The Phase 2 outputs: endpoint catalog, class eligibility, `reports/`, `hunt/`,
  `raw/leads.jsonl`, held Phase 1 browser profiles.

## Produces

- `hunt/RECON-NOTES.md`: untested Tier 1 shapes, pending classes, blocked retries,
  partial findings, chains not attempted.
- The close-out ledger, with coverage, report health and cleanup.
- Released browser profiles and stopped listeners.

## Next

Goal cycles: `bb-browser-walk` and `bb-critical-hunt`. Then `bb-triage`.
