# Phase 07 detail: screenshots, v2 report, manual, and package

Open this file before capturing proof or writing any `v2/` package. The local
safety override in `SKILL.md` wins: never paste or store passwords, cookies,
tokens, API keys, or recovery material in a report, manual, log, or
`sensitive/` file. Refer to accounts by label and log in through Secure Vault
or manual takeover. Prepare the report only; submit solely after cxylaze bug hunter approves
that exact report.

## Genuine screenshots, never synthesized

Capture proof as it is proved, with approved tooling only, and reference each
image inline at the step it proves. Every image must be a screengrab of a real
window showing real output the target actually produced. Never generate, paint,
recreate, mock, or reconstruct command output, DevTools output, browser frames,
an email, or target state.

- Terminal: `your-terminal-capture "<command>" <finding>/v2/screenshots/NN-name.png`
- Browser or DevTools: `your-browser-capture <profile-N> <out.png> [--devtools] [--crop-devtools|--crop-page]`, against the profile already acquired for this finding
- Console command with output: `your-console-capture <profile-N> "<js>" --clear`, then `your-browser-capture`
- Received mail: `your-mail-viewer --to <addr>`, then `your-page-capture <local-url> <out.png>`

Reference every capture as `![caption](screenshots/NN-name.png)` and nothing
else: HTML comments, bold labels, and prose references do not render and
silently waste the capture. If a capture attempt fails, leave a specific
temporary `![SCREENSHOT NEEDED: account, action, snippet, expected visible result]()`
placeholder and record why, so P08 can retry. Never fabricate an image and never
downgrade a valid finding because one capture tool failed. P09 cannot hand off a
report until every placeholder is replaced by a genuine capture.

This format has no video: never add a `## Video PoC` section, a watch-the-video
callout, or a `poc.mp4` reference. Do not run ffmpeg or any video tooling.
Apply the same directive to every sub-agent.

Before every browser capture, close all unrelated tabs and windows, keep
exactly one target tab plus docked DevTools only when needed, and dismiss
crash-restore, password-manager, download, permission, extension, and
notification UI. Reject any image exposing another program, target, prior hunt,
profile label, inbox, unrelated URL, or unrelated account.
`your-browser-capture` refuses multiple page tabs by default; use its override
only when visible multi-tab state is required proof and every tab belongs to
this finding.

Keep no more than six public screenshots by default. Seven to ten require
genuinely multi-stage proof and a specific private gate justification; more than
ten cannot pass. Move extra captures to the private archive. P09 owns the final
set and re-captures anything whose command it corrects.

## Public v2 report shape

Follow `{{report_format_path}}` exactly: its platform-specific headings,
classification field, Markdown rules, attachment rules, and plain-language rule.
Name each account, record, data item, object, and state directly. Never use
`fixture` or `fixtures` as testing shorthand in public prose. Never use em
dashes anywhere in the reports.

- Reproduction opens with a runnable fastest-proof block: the actual command or
  exact click sequence plus its matching inline screenshot. A decisive command
  buried at step 3 behind setup is the most common reason a triager stalls. A
  screenshot beside "run steps X through Y" is not a runnable fastest proof.
- Next, a scan-friendly Prerequisites block, 150 words maximum: accounts and how
  triage obtains them, tooling binaries and load-bearing flags, environment
  needs (VPN, IP allowlist, geo, residential egress, WAF), timing windows, side
  effects, and what the attacker does not need. If the reproduction needed a
  VPN, a proxy, a specific geo, or a 403 retry, that belongs here.
- Business Impact, HackerOne Summary, and HackerOne Impact: 130 words maximum
  each. Whole public report: target 500 to 1,000 words, no minimum, hard
  maximum 1,500. These sections are triage summaries, not escalation logs.
- Write like a researcher explaining the issue, not a laboratory log.
  Reproduction dates, exact byte counts, hashes, full identifiers, raw HTTP
  statuses, timing, and test history stay in reproduction output or private
  evidence. A concise business-scale count may remain when it changes severity;
  proof metadata does not.
- Give each fact one public home. Synthesize proven results instead of appending
  one paragraph per angle. Move raw evidence paths, exhaustive field lists, HTTP
  detail, negative-result matrices, remediation discussion, and test history to
  reproduction or private evidence.
- Steps are directions only: one action each, no scale arguments or
  justification holding a step number, every core claim-bearing step carrying a
  command, every researcher-owned value carrying an explicit swap instruction,
  and no step pinned to perishable state without a fallback.
- The internal TLDR sits directly under Title with the exact markers the
  selected format defines, and exists only for internal preparation. P09 removes
  it before PASS.
- PoC snippets stay inline in numbered reproduction steps unless the selected
  format explicitly routes an executable attachment.
- Reproduction starts from the stated attacker capability, acquires each
  prerequisite in order, then invokes the vulnerable behavior. Cite or preserve
  evidence for both acquisition and impact. The same acquisition steps appear
  before first use of each value in both `report.md` and `report-manual.md`.
- Every curl or DevTools snippet must be one that was run and confirmed to work
  verbatim. Every payload or command referenced must exist and be copy-paste
  ready, with no dangling references. Use a current Chrome User-Agent in every
  command, verified current at run time, and never copy a UA forward from an
  older report or existing script.

Proof medium is the fastest confirmation for a triager who has never seen this
target, chosen by how much state the proof carries, per "Choosing the proof
shape" in `{{report_format_path}}`, not by vulnerability class. Chrome DevTools
or UI is usually fastest for an authenticated bug because the session rides
along; a single unauthenticated command is fastest when no session is needed; an
attached script earns its place once the chain carries state. Showing both ways
is fine when it adds clarity. Do not force a browser reproduction onto a finding
that is naturally a terminal one, or the reverse, and do not pick terminal
because it is easier to automate. Where an awkward step is unavoidable, add one
clause on why, for example "it is httpOnly, so JavaScript cannot read it, but the
DevTools Application tab can".

Data-exposure proof defaults to exact values: up to three safe representative
records, three when available, impact-bearing fields unmasked exactly as
returned, never more than three displayed; use aggregate counts for scale. An
attached script defaults to full output for the same bounded sample and offers
masked output only through explicit opt-in, with the exact masked-mode command
in script help and the report, stating that masking is local. Never let masked
output be the only evidence for claimed leakage when the exact value can safely
be shown. Under the local override, use researcher-owned dummy records for this
proof, not real-user data.

## report-manual.md (mandatory for every PROVEN finding)

An internal, fully private artifact, like `ESCALATION-LOG.md`: it lives in
`v2/` but is never submitted and does not follow `report-format.md`. It is the
exact cold-start verification and capture script for P08 and P09: every action
from setup through genuine screenshot capture, with nothing assumed and no
unstated precondition, so later phases reproduce independently and confirm each
image still matches the final command.

- **Zero assumptions, zero unmet preconditions.** Start from a cold machine
  state: acquiring or opening the right browser profile, the exact login step
  for the named account label through Secure Vault or manual takeover (never a
  pasted password), any second account, tab, OOB listener, or VPS the
  reproduction needs and how to bring it up, and what page to land on. If the
  bug needs a starting state, the steps that create that state are part of the
  script, not a precondition.
- **Real non-secret values inline.** Paste profile numbers, CDP ports,
  account, org, and resource IDs, and URLs verbatim. Secrets are the exception
  under the local override: account labels and the vault or manual login step
  stand in for passwords, cookies, and tokens. The only placeholders allowed
  are `![SCREENSHOT NEEDED: ...]()` markers.
- **Proof shape by state carried:** one request with no state, inline command
  only; two to four requests with no value carried between them, inline
  sequence or one `fetch()` in an already-authenticated tab; five or more
  requests, a value carried step to step, a loop, or an OOB listener, attach
  `poc.py` or `poc.sh` and still show the decisive request inline.
- **Exact, ordered, numbered steps** from cold start through observed impact,
  no skipped clicks or assumed knowledge. Each visual step names the genuine
  PNG captured in P07 and the exact approved command used to create it. If
  capture failed, record `![SCREENSHOT NEEDED: what to capture, where, failure reason]()`
  for the P08 retry.
- Every curl or DevTools-console snippet is paste-tested verbatim, exactly as
  in `report.md`.

## v2 folder contents

Strictly limited to: `report.md` (lowercase, exact filename, never
`REPORT.md`), `report-manual.md`, `ESCALATION-LOG.md`, `screenshots/`, and
top-level public attachments named and required by `report.md`.

- A `poc.py`, `poc.sh`, or server file is expected whenever proof carries state
  (five or more requests, a value carried step to step, a loop, or an OOB
  listener). Write the script for someone else's hands: prompt for the
  triager's own credentials rather than embedding researcher credentials,
  expose host and limit overrides, read current state before writing it back,
  and revert on interrupt as well as on success. Present the script as a
  co-equal path in the Reproduction preamble, not a footnote.
- `screenshots/` holds genuine captures taken during this phase.
- A curated HAR may stay at the v2 root only when the report links it and triage
  needs it.
- All unlinked raw evidence, HTTP response bodies (`*.html`), non-secret
  captured headers, enumeration dumps, route matrices, and large TSV or CSV go
  into `<finding>/v1/evidence/`, not v2. Cookies, CSRF tokens, and other
  secret-bearing captures go in neither; redact them or reference by label.
- Never place public attachments inside a nested directory. Delete plumbing
  scripts such as `cdp.py`, `login.py`, `__pycache__/`, and browser drivers after
  use. Keep v2 lean and triage-ready.
- Choose the exact matching entry from `{{classification_catalog_path}}`. If the
  final severity differs from the folder name, rename the finding folder after
  all work completes, preserving slug and contents.

`ESCALATION-LOG.md` contents, in order: `## Origin provenance` copied verbatim
from the v1 report (or the provenance-gap marker), v1 original severity,
classification, and claimed impact, the prerequisite ledger with evidence paths
and reachability verdicts, credential liveness where applicable, each escalation
angle with its result plus the refs actually used and any unresolved proof gap,
`## Counterevidence` with evidence paths and the severity-change condition, then
the final v2 severity. The escalation log is the report authority for what was
actually tried.
