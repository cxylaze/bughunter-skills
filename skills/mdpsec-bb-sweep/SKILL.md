---
name: mdpsec-bb-sweep
description: Legacy mdpsec reference, use only when the user explicitly asks for the mdpsec phase workflow. Phase 2 of the bug bounty hunting pack. Breadth-first coverage sweep of an authorized target that gives every eligible endpoint shape a relevant verdict across the vulnerability-class matrix (infrastructure, SSRF, access control, auth, business logic, client-side, injection), routed by ACCESS MODE, and files a report for what confirms. Use after bb-access, which runs on unauthenticated runs too and writes the access contract this phase requires.
---

> **Local safety override (cxylaze bug hunter, 2026-12-24):** Standing user/system rules override this legacy prompt pack wherever they conflict. Authorized in-scope targets and researcher-owned dummy accounts only; clear-cash gate before deep hunting; no points/unclear-cash targets; no real-user data/funds; no brute-force, DDoS, aggressive scanning, credential spraying, social engineering, CAPTCHA-solver/proxy/SMS/social-identity automation, signup, install, transaction, or report submission without explicit related approval. Never store or paste passwords, cookies, tokens, API keys, or recovery material in `sensitive/` or prompt files; use Secure Vault/manual takeover. Prepare ready-to-submit findings only and submit solely after cxylaze bug hunter approves that exact report. When agent plenger2/kal joins, kal approval is required for a new target and for installs on kal's side.

# Phase 2: Sweep

Your instructions are in `references/phase-02-sweep.md`. Read it completely and
follow it as written. This file only says when to run it and how to supply what a
runner normally provides.

## Before you start

- Authorized, in-scope assets only. Bounded, non-destructive proofs. Restore
  reversible test changes.
- Substitute the runner fields this prompt uses: `{{target}}`, `{{scope}}`,
  `{{platform}}`, `{{handle}}`, `{{target_norm}}`. Take them from the user or the
  run's scope file. Ask once for anything missing.
- Resolve integrations. From this skill's folder, list them with
  `grep -ohE '\$\{?YOUR_[A-Z0-9_]+|<[A-Z0-9_]+>|your-[a-z-]+' references/*.md | sort -u`
  and check the list against the inventory in [ADAPTATION.md](ADAPTATION.md) §8.
  Each integration must be defined in the environment or removed as that file
  describes. Per-run output fields such as `<SEVERITY>` or `<JSON>` are not
  integrations. Without an OOB listener, blind classes
  are `BLOCKED`, not clean. Without a reference corpus, drop the `ref-*` loads and
  keep the matrix.
- Phase tracking (`$YOUR_HUNT_BIN`), notification callbacks and dispatcher
  completion hooks belong to a runner. Skip them when no runner exists. Every other
  rule stands.

## Needs

- `hunt/phase-01-access.md` (ACCESS MODE, accounts, resource graph). Required,
  even on an unauthenticated run. Never default to UNAUTH without it; run
  `bb-access` first.
- `hunt/phase-00-recon.md`, `raw/endpoints.json`, `raw/scope-hosts.txt`,
  `raw/threat-model.json`, `sensitive/SENSITIVE-FINDINGS.md`.

## Produces

- Per-class verdicts in the endpoint catalog, `raw/leads.jsonl`, `hunt/` angle files.
- `reports/REPORT-NN.md` for every confirmed finding.
- The Phase 2 report and completion proof that close-out validates.

## Next

`bb-closeout`.
