# Phase 9 detail: correcting a valid report (Stage 5)

Open from `phase-09-triage-gate.md` Stage 5, only for a finding that passes
the global floor and every applicable class-specific/researcher-value floor
(non-SSRF Medium/High/Critical with session-swap, read-only, and credential
checks passed; SSRF High/Critical). Correct the current report in place
before PASS. The local safety override in `../SKILL.md` wins on secrets and
real-user data: never store or paste passwords, cookies, tokens, API keys, or
recovery material in report files; use Secure Vault/manual takeover.

## Classification, severity, title, summary, impact

- Set the classification field required by `{{report_format_path}}` to the
  exact best catalog entry. Set `## Severity` from Bugcrowd VRT priority when
  scored, from concrete proven impact for `priority: null`, and from
  evidence under HackerOne rules (see main file Stage 4).
- HackerOne: calculate the requested CVSS version from the proven path, add
  exact vector and score under `## CVSS`, and make the score band match
  `## Severity` and the folder prefix. Write a standalone `## Impact` at the
  report end; keep it out of Description and do not duplicate Summary,
  reproduction, or fix text.
- Rewrite the title impact-first so vulnerability class, exact component, and
  strongest proven attacker outcome stand alone.
- HackerOne Summary: three to five short sentences, normally 60–100 words,
  never above 130. Lead with attacker outcome, then broken boundary, affected
  scope, and material exploit conditions or limits. No freshness sentence or
  evidence-log paragraph.
- Narrow or strengthen remaining impact/Summary text to the fresh proven
  result. Rewrite affected prose holistically after any revision or
  escalation; never append one paragraph per attempt. Business Impact or
  HackerOne Impact is a triage decision summary: target 50–100 words, hard
  maximum 130. Prerequisites is a scan-friendly setup list: target 50–100
  words, hard maximum 150. Full proof lives in Reproduction and private
  evidence, not essays.
- Remove from Impact and Prerequisites: duplicated proof, raw evidence-path
  inventories, exhaustive field lists, HTTP detail, negative-result matrices,
  remediation discussion, and test history, unless one concise fact is
  required to establish severity or reproduce the finding.
- Write like a researcher explaining the issue to a triager, not a laboratory
  log. Remove reproduction dates, exact byte counts, hashes, full
  identifiers, raw HTTP statuses, response timing, and test-history metadata
  from Summary, Business Impact, and HackerOne Impact; keep them in PoC
  output, reproduction results, screenshots, or private evidence. A concise
  business-scale count may remain when it changes severity.

## Length, structure, screenshots, prerequisites

- Compress the whole public report for triage. No minimum; target 500–1,000
  words and fail every report above 1,500 words. The report-writing agent
  cannot grant itself a length exception; manual researcher review is
  required before any report above that limit can proceed.
- Each fact has one home. Summary is the decision overview. Proof of Concept
  or Fastest proof is the decisive action. Steps contain setup and executable
  actions. Impact contains consequences and limits. Recommended Fix contains
  remediation. Archive holds alternate paths, exhaustive controls, failed
  attempts, and test history.
- Integrate each escalation delta into the one most relevant public section;
  do not repeat it across Summary, Reproduction, Impact, and Recommended Fix.
  Keep a secondary result private unless it changes severity, the core
  attacker path, or a material limitation.
- When an attached one-command PoC proves the complete chain, it is the
  primary public reproduction. Steps may explain setup, invocation, expected
  result, and the decisive request, but must not restate the script command
  by command. More than three public shell blocks alongside an invoked `.py`
  or `.sh` PoC fails.
- No more than six public screenshots by default. Seven to ten only for
  genuinely multi-stage proof, with a private
  `- Screenshot count exception: <reason>` line in `P09-TRIAGE-GATE.md`.
  More than ten cannot pass. Move superseded, alternate-path, and duplicative
  captures to `archive/`; existing screenshots never justify retaining a
  public proof branch.
- Reconcile Prerequisites against the exact state used by the successful
  proof: remove any claimed account, role, free seat, token, victim action,
  environment, or timing requirement the passing proof did not need; add any
  load-bearing condition it did need.
- Remove unsupported counts, personal-data classification, latent resolver
  impact, speculative chains, and the intended public subset from the
  security claim. Preserve an honest scoping note where useful.
- Correct every broken or stale reproduction snippet, then execute the final
  text verbatim.

## Triage-replicability checks — apply every one

Each corresponds to a defect that has shipped in a real submitted report.

1. **Fastest proof exists and runs.** Reproduction opens with the single
   lowest-friction action returning the decisive observation, executed
   verbatim by you. The actual runnable command or exact click sequence sits
   inside Fastest proof, followed by the matching inline screenshot. "Run
   steps 2 through 5" plus a screenshot is not a fastest-proof block. If the
   decisive command sits at step 3 or later, copy or promote it. If no
   single action proves the bug, include the shortest honest command
   sequence here, not only a reference to later steps.
2. **Prerequisites block exists** and covers accounts and how triage obtains
   them, tooling binaries and load-bearing flags, environment (VPN, IP
   allowlist, geo, residential egress, WAF), timing windows, side effects,
   and what the attacker does not need. Missing environment facts are the
   most expensive omission: they produce a "not reproducible" verdict on a
   working bug. If your reproduction needed a VPN, proxy, specific geo, or a
   proxy retry, that fact belongs in Prerequisites.
3. **Every step is an action.** Move scale arguments, enumerability analysis,
   data tables, remediation advice, negative-results discussion, and "no
   action needed" asides out of the numbered list into Business Impact or an
   unnumbered note.
4. **Every claim-bearing step carries a command.** If a step asserts a
   response and shows only a screenshot, add the request or delete the claim.
5. **No step exceeds roughly 60 words of prose.** Longer means explanation
   crept into a direction; split it or move the prose out.
6. **Substitution is stated per value.** Every researcher-owned email,
   handle, org or tenant ID, object ID, and hosted PoC hostname carries an
   explicit swap instruction at or before first use.
7. **No step is pinned to perishable state** without a fallback. Bundle
   hashes, "current newest" IDs, rolling content windows, promo campaigns,
   and live third-party records must be harvested by an earlier step or carry
   an "if this returns empty, pick any value from step N" line.
8. **No blind write-back.** A step that writes to a real record must read
   current state first, or state exactly what the safe value is and why.
9. **Screenshot references render, and images match the shipped commands.**
   Only `![caption](screenshots/NN-name.png)`. Reject
   `<!-- SCREENSHOT: ... -->`, `**Screenshot:** \`path\``, and `See \`path\``
   prose references. Every referenced path must resolve and every PNG
   retained in `screenshots/` must be referenced; move extra captures to
   `archive/`. Any image whose command you corrected must be re-captured, not
   reused. Inspect full browser UI, not page content alone. Reject unrelated
   tabs, windows, programs, targets, prior hunts, profile labels, inboxes,
   URLs, accounts, crash-restore prompts, password-manager UI, downloads,
   permissions, extensions, and notifications. Browser captures use exactly
   one target tab plus docked DevTools only when needed; multiple visible
   tabs pass only when tab state is required proof and every tab belongs to
   the same finding.
10. **Attachment names match disk exactly.** A report naming `capture.har`
    while the file is `capture-final.har` sends triage looking for something
    that does not exist.
11. **No video anywhere.** Remove any `## Video PoC` section, watch-the-video
    callout, `poc.mp4` reference, and stated duration.
12. **User-Agent is the current Chrome UA** from `$YOUR_PROJECT_RULES`
    (pack pin: Chrome 154; a newer current version named there wins) in every
    command.
13. **Attached script, when one exists, is a co-equal path** in the
    Reproduction preamble, is safer than the prose it replaces, prompts for
    the triager's own credentials rather than embedding researcher
    credentials, and exposes host or limit overrides. For data-exposure
    proof, default execution shows full, unmasked values for no more than
    three representative records and an explicit opt-in mode masks them
    locally; report and script help give the exact masked-mode command.
    Execute default full mode verbatim once. (Local override: representative
    records are owned/dummy data; do not expose real-user values.)
14. **Researcher-hosted PoC infrastructure becomes durable.** Read
    `$YOUR_HELPERS_ROOT/your-poc-runtime.md`. Every hosted dependency needs a
    private `archive/POC-RUNTIME.json`, exact finding binding, attached
    server, redeploy instructions, and host override. Promote each temporary
    deployment through the managed runtime control API. PASS requires process
    supervision plus a fresh external semantic health check, not one
    successful page load. A report with no hosted dependency still writes
    `{"required":false,"deployments":[]}`. For DNS rebinding, prefer verified
    `your-rebinding-service` with bounded retries; require a deterministic
    server fallback accepting triage-owned `REBIND_BASE` unless another
    self-contained deterministic path exists; launch the fallback locally on
    a safe test port and verify expected answers, both encoded IPs, exact
    hostname, expected signal, and cleanup. That portable shape is
    `required:false`, and every research-time DNS listener must be stopped.
    Do not pass a report dependent on manual researcher-operated DNS, because
    the managed runtime does not yet support UDP port 53 or DNS semantic
    health.
15. **Public prose uses plain triage language.** Name each account, record,
    data item, object, and state directly. Reject testing shorthand such as
    `fixture`/`fixtures`; use `test account you own`, `controlled test
    record`, or `seeded test data`. Literal endpoint, field, or filename
    values may retain the word inside inline code with a plain explanation.
    Replace internal phase labels in public variables and generated test
    resource names with semantic names (`p10OrgId`, `p10ApiKey`, `p10KeyId`,
    `p09-revocation` are invalid public names even when snippets work). For
    every interactive or hidden input, state exact triage-owned source,
    expected value, invisible behavior when applicable, and the Enter or
    submit action before input.

## Redaction

Do not over-redact disposable program test evidence, but never place
passwords, cookies, tokens, API keys, or recovery material in public
artifacts or files, and never expose real-user data. Hide every password and every researcher-infrastructure secret; never
place mailbox keys, hosted-service or SSH keys, VPN, proxy, cloud,
control-plane, personal, shared, or production credentials in public
artifacts. Disposable researcher-owned test emails/usernames and object IDs
may remain visible when they clarify reproduction or impact.

Do not mask impact-bearing values in bounded data-exposure proof on
owned/dummy records: show up to three safe representative records exactly as
returned, using three when available, and state that output is complete.
Masked field shapes, stars, hashes, or counts alone do not prove disclosure.
Use aggregate counts only for scale beyond three records.

Correct over-hidden attached helpers before PASS: visible input for the test
account email, username, and OTP unless a concrete report-specific reason
requires hiding them; hidden input for password. Never make a worker inject a
private mail-store key or another researcher-infrastructure secret through a
recorded browser, DevTools, terminal, or device surface.

## Manual, format, placeholders, folder rename

- Update existing `report-manual.md` or `archive/report-manual.md` to the same
  final commands and expectations. Create root `report-manual.md` only when
  neither exists. It remains source material for the private capture runbook.
- Update stale User-Agent values to current Chrome.
- Preserve the required report format and remove any internal-only TLDR before
  pass. For Bugcrowd, the exact marked Internal Reference CVSS block may be
  retained as private comparison data or removed for submission-facing
  source; submission bundling strips any retained block from public artifacts.
- Replace every screenshot placeholder with a genuine PNG captured from the
  final command or action. Caption names account, action, visible result,
  capture surface, and producing snippet. A report with any remaining
  placeholder is not ready for PASS handoff.

Then synchronize the finding folder severity automatically. A severity change
within the submission floor is housekeeping, not rejection. Do not run the
pass rename flow for final Low/Informational findings; preserve the current
basename and use the rejected archive flow.

```bash
VERSION_NAME="$(basename "$PWD")"
FIND_DIR="$(dirname "$PWD")"
CURRENT_FINDING="$(basename "$FIND_DIR")"
DIG_ROOT="$YOUR_DIG_ROOT"
SLUG="${CURRENT_FINDING#*-}"
FINAL_FINDING="<FINAL-SEVERITY-PREFIX>-$SLUG"
if [ "$CURRENT_FINDING" != "$FINAL_FINDING" ]; then
  DEST="$DIG_ROOT/$FINAL_FINDING"
  test ! -e "$DEST" || { printf orange > "$FIND_DIR/.dscolor"; echo "P09_RENAME_COLLISION: $DEST"; exit 42; }
  cd "$DIG_ROOT"
  mv "$FIND_DIR" "$DEST"
  cd "$DEST/$VERSION_NAME"
fi
```

Never overwrite the destination. On `P09_RENAME_COLLISION`, stop PASS
preparation, write `BLOCKED.md` and the final gate record for
`NEEDS-EVIDENCE`, keep the finding in place and orange, then continue to
Final output. After a successful rename, all final paths and colour writes
use the new folder.
