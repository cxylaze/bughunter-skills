# Phase 9 detail: submit-ready proof package (Stage 6)

Open from `phase-09-triage-gate.md` Stage 6. Run only after Stages 0–5
establish a PASS candidate. P09 captures and validates the final screenshots
now; no later manual screenshot phase exists. The local safety override in
`../SKILL.md` wins: no signup, CAPTCHA-solver/proxy automation, or secret
storage without explicit approval; passwords/tokens/keys live in Secure
Vault, not in files.

## 6A. Fastest proof shape for triage

Choose by how much state the proof carries, not by vulnerability class,
exactly as `{{report_format_path}}` specifies:

1. One request, no state: inline command only, nothing attached.
2. Two to four requests, no value carried between them: inline sequence, or
   one `fetch()` in an already-authed tab.
3. Five or more requests, a value carried step to step, a loop, or an OOB
   listener: attached `poc.py`/`poc.sh`, with the decisive request still
   shown inline.

Do not choose a surface because it is easier to automate, and do not force a
browser repro onto a naturally terminal finding or the reverse. A browser
paste is usually fastest for an authenticated bug because the session rides
along; a single unauthenticated command is fastest when no session is needed.
Record the reason for a device-only or terminal-only selection. Where an
awkward step is unavoidable, the report explains why in one clause.

## 6B. Account portability

Verification happens in this finding-scoped worker; a warmed browser profile
is not a deliverable and the final report must remain portable to
triage-owned state.

Do not create platform-domain accounts until Stages 0–5 have independently
proven the report and established a PASS candidate with the existing
catch-all research accounts or unauthenticated proof. For an authenticated
PASS candidate, attempt to prepare every researcher-owned account used by the
submitted proof with a distinct alias for this report's platform:

- Bugcrowd: `<PLATFORM_ALIAS_BASE>+<unique>@<BUGCROWD_ALIAS_DOMAIN>`
- HackerOne: `<PLATFORM_ALIAS_BASE>+<unique>@<HACKERONE_ALIAS_DOMAIN>`

Never use bare `<PLATFORM_ALIAS_BASE>` addresses. Both alias domains forward
to `$YOUR_FORWARDED_INBOX`; filter verification mail by expected subject and
request timestamp. Create equivalent platform-alias accounts only now,
reproduce the claimed attacker path and controls with them, and capture the
final submitted evidence from those accounts when the attempt succeeds.

Platform aliases are preferred final-proof identities, not a hard PASS
prerequisite. If the target blocks, delays, denies, or cannot provision the
platform alias, fall back to the already proven catch-all account after a
bounded attempt: one unique platform alias per required account, plus at most
one clean finding-owned browser-profile retry when the failure could be
profile, egress, captcha, or stale browser state. Do not create repeated
target records merely to obtain platform branding. Delivery incomplete after
the target's documented normal window, a deterministic domain rejection, an
exhausted approved captcha solver, or the same failure on the clean retry
authorizes fallback.

Fallback requirements:

- The catch-all account is researcher-owned, equivalent in role, tier, state,
  and affected path, freshly login-verified, and sufficient for every
  submitted claim and control.
- Use genuine catch-all screenshots and evidence; never retain missing
  platform-alias screenshot references or placeholders.
- Record the alias domain, exact failure class, attempt count, timestamps,
  and catch-all equivalence in `P09-TRIAGE-GATE.md` and
  `archive/REPRO-RUNBOOK.md`.
- Add a short neutral note to `report.md` prerequisites or supporting
  material: final reporter validation used a researcher-owned catch-all
  because account creation, verification, or provisioning with the relevant
  platform researcher alias did not complete; state the exact failure without
  implying the vulnerability depends on that alias; tell triage to use any
  mailbox they control.
- Mark Accounts ready and email policy compliance
  `PASS (CATCHALL FALLBACK)` when all fallback requirements pass. The
  platform-alias failure alone must not produce `NEEDS-EVIDENCE`.
- Use `NEEDS-EVIDENCE` only when neither the platform alias nor an equivalent
  catch-all can provide repeatable final proof, or the catch-all differs in a
  load-bearing role, tier, state, or behavior.

Do not reject or block a valid finding solely because earlier phases correctly
used catch-all accounts or the target did not accept the platform alias.
Fully unauthenticated reports require no account and must not create one only
for platform branding.

Account readiness, for every researcher-owned account required for repeatable
verification (prepared only after Stages 0–5 establish a PASS candidate;
reuse a valid account when role and state match; create a new self-service
account when required and allowed):

- Verify every account can be logged into from a fresh browser, or document
  the exact OAuth/MFA path when password login is impossible. Credentials
  stay in Secure Vault/manual takeover; record only where they are held,
  never the values, in `archive/REPRO-RUNBOOK.md`.
- Confirm the report tells triage how to obtain each account itself, not just
  which account the researcher used: signup URL, tier, geo or verification
  requirement. If an account cannot be self-registered, the report says so
  plainly and says what the program must provide.
- Never put a password in `report.md`, screenshots, public PoC attachments, or
  terminal history shown to triage. Disposable test emails/usernames and
  object IDs may appear publicly when useful; researcher-infrastructure
  secrets never may, and neither may cookies/tokens/API keys under the local
  override.
- If registration, login, role setup, mailbox access, MFA, payment, KYC,
  invite, or device state cannot be made repeatable with either the preferred
  platform alias or an equivalent catch-all fallback, use `NEEDS-EVIDENCE`.
- After live proof and capture, restore every account and test object to the
  exact documented verification start state. Verify login, roles,
  relationships, object state, and reusable inputs once. Replace consumed
  one-time links, tokens, or accounts. Do not hand the researcher a
  post-exploit or non-repeatable state.
- Never make reproduction depend on reacquiring the server browser profile,
  cookies, local storage, or terminal history.

## 6C. Runtime input provenance

For every pasted command, snippet, URL, email, ID, token, key, cookie, object
reference, or state value, answer before its first use:

1. Where P09 obtained it during verification.
2. Where triage obtains its equivalent.
3. Whether the source is visibly shown or described because it must remain
   private.
4. Which account or role owns it.

Safe browser-accessible values must be acquired in ordered runbook steps
before use; never start with an unexplained copied value. Where a value flows
between snippets, the report chains it through storage or a printed `export`
line rather than asking anyone to copy an identifier by hand.

## 6D. Final screenshot set

P09 owns the authoritative screenshot set. Re-capture anything whose command
you corrected in Stage 5, because a corrected command with an old image
ships proof that does not match the shipped steps.

Capture genuinely, with the approved tooling only. Never generate, paint,
recreate, mock, or reconstruct an image:

- Terminal: `your-terminal-capture "<exact report command>"
  screenshots/NN-name.png`. The visible command must match one complete public
  report shell fence exactly. Never prepend `cd`, environment setup, wrapper,
  or harness plumbing unless that exact text is part of the public snippet.
  Never expose workstation paths, `$YOUR_BROWSER_HOME/`, `.hunt-runs`,
  `your-hunt-run`, `your-hunt-tracker/recon`, or another internal path. When
  a script needs relative files, prepare a private directory and use
  `your-terminal-capture --cwd "$PRIVATE_DIR" "./poc.sh" ...`; `--cwd`
  changes execution context without changing the visible command. The prompt
  shows the working-directory basename, so make the final directory neutral,
  such as `proof`; never expose `p09-*` or another internal phase label
  there. The terminal caption must say terminal or shell. Require SHA-bound
  `terminal-capture-v1` provenance and visually compare the command shown in
  the PNG with the public snippet before PASS.
- Browser or DevTools: `your-browser-capture <profile-N>
  screenshots/NN-name.png [--devtools] [--crop-devtools|--crop-page]` on the
  profile leased for this finding.
- A Console command with its output: `your-console-capture <profile-N> "<js>"
  --clear --expect-text "<decisive visible result>"`, then
  `your-browser-capture <profile-N> screenshots/NN-name.png --devtools
  [--crop-devtools]`. Console PoCs always require genuine docked DevTools;
  never use `your-terminal-capture`, `--no-devtools`, an in-page proof panel,
  or another surface as substitute Console evidence. Some targets replace
  `console.log` with a no-op; when the helper reports this, update the final
  report snippet and attachment to emit decisive output through native
  `console.warn` or `console.dir`, then rerun the same genuine DevTools flow.
- Received mail: `your-mail-viewer --to <addr>` then
  `your-page-capture <local-url> screenshots/NN-name.png`.
- Native findings: real device capture.

Cover at minimum the low-privilege starting state, the decisive result, and
the control that shows the boundary exists. Reference every capture as
`![caption](screenshots/NN-name.png)` and nothing else; the caption states
account or role, action, which snippet produced the output, and what triage
should be looking at.

Show up to three distinct safe representative records, using three when
available, plus honest total scale; never capture more records than proof
needs. Data-exposure screenshots default to full, unmasked values for those
bounded representative records (owned/dummy records under the local
override): when disclosure of the value establishes impact, the exact value
is decisive and field names, stars, hashes, or counts alone are insufficient.
State that values are shown exactly as returned. Minimize by limiting
records and projecting only impact-bearing fields with real commands such as
`jq`, never by masking those fields or painting, editing, or reconstructing
the image. Passwords and researcher-infrastructure secrets remain prohibited.

Every PNG retained in `screenshots/` is referenced and every reference
resolves; the count limit lives in
[phase-09-report-correction.md](phase-09-report-correction.md).

If capture fails, retry only through the same required genuine surface. For a
Console PoC, retry `your-console-capture`, use another real DevTools frontend
input method, capture full docked DevTools instead of cropped, or use native
`console.warn`/`console.dir` when the target suppresses `console.log`;
update the shipped snippet to match the capture. Otherwise use
`NEEDS-EVIDENCE`. Terminal output and in-page panels never satisfy Console
evidence. For browser-only or native proof, retry that same real surface.
Never fabricate an image. Keep the finding active with `NEEDS-EVIDENCE` and
the exact blocker when a required surface cannot be captured. Never PASS with
substitute evidence, a placeholder, or a missing decisive image.

## 6E. Private capture runbook

Write `archive/REPRO-RUNBOOK.md`, mode `0600`, with this exact structure.
Every runbook step must match the final `report.md`: the report tells triage
how to use its own accounts; the runbook substitutes the exact researcher
values, with the Password line recording only where the credential is held.

```markdown
# Private Reproduction Runbook

Status: READY
Verification environment: SERVER

## Preconditions

- Required accounts: <count>
- Roles: <ATTACKER/VICTIM or ACCOUNT A/ACCOUNT B>
- Access tiers: <free, trial, paid, admin, other>
- Tooling: <exact binaries and versions>
- Environment: <VPN, geo, residential egress, WAF behaviour, or NONE>
- Timing windows: <exact, or NONE>
- Mailbox/MFA/device needs: <exact>
- Account email policy: <CATCHALL | BUGCROWD-ALIAS | HACKERONE-ALIAS | CATCHALL-FALLBACK, plus platform-alias attempt and exact fallback reason>
- Victim interaction: <exact or NONE>
- Attacker does not need: <important absent access>
- Side effects and revert: <exact, or NONE>
- Server profile dependency: NONE

## Account Inventory

### <ATTACKER ACCOUNT | VICTIM ACCOUNT | ACCOUNT A | ACCOUNT B>

- Login URL: <exact>
- How triage obtains an equivalent: <signup URL, tier, requirements>
- Username/email: <exact researcher test value>
- Email policy compliance: <PASS | PASS (CATCHALL FALLBACK), with platform-alias attempt result when fallback was used>
- Password: <where held in Secure Vault / NOT REQUIRED (OAuth/passwordless)>
- Role and tier: <exact>
- MFA/OTP source: <exact>
- Starting state: <exact>

Use `Account requirement: NONE` when the report is fully unauthenticated.

## Runtime Input Provenance

| Input | First used | Researcher source | Triage source | Owner |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

## Capture Steps

1. <account label, exact URL, click/paste/action>
   - Copy from: <exact source>
   - Paste/run: <exact report Snippet N or action; terminal captures must use
     exact public shell fence with no visible harness wrapper>
   - Expected visible result: <exact>
   - Screenshot needed: <exact capture instruction or NONE>

## Expected Impact

- Strongest visible proof: <exact>
- Representative records or state: <exact>
- Control comparison: <exact>

## Final Package Checklist

1. Confirm final stills exist under `screenshots/` with stable descriptive filenames.
2. Confirm report contains no `![SCREENSHOT NEEDED: ...]()` placeholder.
3. Confirm every screenshot uses `![caption](screenshots/NN-name.png)` and nothing
   else. Never use an HTML comment, a bold label, or a prose reference.
4. Confirm every referenced screenshot path resolves, every retained PNG decodes,
   and every PNG in `screenshots/` is referenced. Move extra captures to
   `archive/`.
5. Confirm report has no screenshot placeholders, broken attachment paths,
   passwords, or researcher-infrastructure secrets.
6. Verify final report, screenshots, and attachments are ready for platform
   upload.

## Reset and Cleanup

1. <exact reset>
```

## 6F. Clean layout and ready-queue handoff

Keep only submission material at the version root:

```text
vN/
  report.md
  screenshots/
    NN-descriptive-name.png
  <report-linked public attachments only>
  archive/
    P09-TRIAGE-GATE.md
    P09-SUBMIT-READY.json
    REPRO-RUNBOOK.md
    report-manual.md
    ESCALATION-LOG.md
```

`archive/` is private and never submitted. Move other drafts, logs, and
internal files beneath `archive/`; preserve report-linked public attachments
at root.

After the gate record is final, keep colour blue and run:

```bash
python3 $YOUR_HELPERS_ROOT/bin/p09-submit-ready.py "$PWD" \
  --workspace-root "$YOUR_WORKSPACE_ROOT" \
  --target "{{target_norm}}"
```

The helper validates the package and atomically moves the whole finding to
`$YOUR_READY_ROOT/<finding>/`. It enforces the mechanical Stage 5 checks:
fastest-proof block present, Prerequisites block present, screenshot
references render and resolve, every retained PNG referenced, named
attachments exist, no video reference or duration, current Chrome UA. It also
records public word and shell-block counts, fails every report above 1,500
words, fails excessive manual shell blocks beside an attached runnable PoC,
and enforces six screenshots by default with a hard maximum of ten for
specifically justified multi-stage proof. For Bugcrowd it resolves the exact
VRT leaf and blocks any VRT/report/gate/folder severity mismatch; a
`priority: null` leaf passes only with explicit exact or closest-honest match
and a concrete impact-based severity rationale. A failure names the exact
rule: fix the report, do not work around the helper.

The helper writes purple only after validation and a successful move. Do not
write purple before the helper and do not move manually when it fails. Keep
the finding blue, fix the exact failure, and rerun the helper.
