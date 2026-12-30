# Skill authoring best practices

> Learn how to write effective Skills that agents can discover and use successfully.

Good Skills are concise, well-structured, and tested with real usage.
Conceptual background: [Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

## Contents
- Core principles
- Skill structure: naming, descriptions, progressive disclosure
- Workflows, feedback loops, and content guidelines
- Common patterns
- Evaluation and iteration
- Anti-patterns
- Skills with executable code
- Checklist for effective Skills
- Detail Files

## Core principles

### Concise is key

The [context window](https://platform.claude.com/docs/en/build-with-claude/context-windows)
is a public good, shared with the system prompt, conversation history,
other Skills' metadata, and the actual request. At startup only metadata
(name and description) from all Skills is pre-loaded; agents read SKILL.md
only when the Skill becomes relevant and additional files only as needed.
But once loaded, every token in SKILL.md competes with conversation
history and other context, so conciseness still matters.

**Default assumption: agents are already very smart.** Only add context
agents don't already have. Challenge each piece: "Does the agent really
need this explanation?" "Can I assume the agent knows this?" "Does this
paragraph justify its token cost?"

Good (~50 tokens) — assumes the agent knows what PDFs and libraries are:

````markdown
## Extract PDF text

Use pdfplumber for text extraction:

```python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

Bad (~150 tokens): explaining that PDF means Portable Document Format,
that libraries exist for PDF processing, that pdfplumber is recommended
because it is easy and handles most cases, that pip installs it first, etc.

### Set appropriate degrees of freedom

Match specificity to the task's fragility and variability.

- **High freedom** (text instructions): multiple approaches valid,
  decisions depend on context, heuristics guide the approach. E.g. a code
  review process: analyze structure, check bugs/edge cases, suggest
  readability/maintainability improvements, verify project conventions.
- **Medium freedom** (pseudocode or scripts with parameters): a preferred
  pattern exists, some variation acceptable, configuration affects
  behavior. E.g. a report template function with `format` and
  `include_charts` parameters to customize.
- **Low freedom** (specific scripts, few or no parameters): operations
  fragile and error-prone, consistency critical, a specific sequence must
  be followed. E.g. "Run exactly `python scripts/migrate.py --verify
  --backup`. Do not modify the command or add additional flags."

Analogy: a narrow bridge with cliffs on both sides needs exact guardrails
(low freedom, e.g. database migrations); an open field with no hazards
needs only general direction (high freedom, e.g. code reviews).

### Test with all models you plan to use

Skills are additions to models, so effectiveness depends on the model.
Test with every model you plan to use: Claude Haiku (fast, economical) —
does the Skill provide enough guidance? Claude Sonnet (balanced) — is it
clear and efficient? Claude Opus (powerful reasoning) — does it avoid
over-explaining? What works for Opus might need more detail for Haiku;
aim for instructions that work well with all of them.

## Skill structure

SKILL.md YAML frontmatter requires two fields (see
[Skill structure](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#skill-structure)):

- `name` — human-readable name, 64 characters maximum
- `description` — one-line description of what the Skill does and when to
  use it, 1024 characters maximum

### Naming conventions

Use consistent patterns; **gerund form** (verb + -ing) is recommended:
"Processing PDFs", "Analyzing spreadsheets", "Managing databases",
"Testing code", "Writing documentation". Acceptable alternatives: noun
phrases ("PDF Processing") or action-oriented ("Process PDFs"). Avoid
vague names ("Helper", "Utils", "Tools"), overly generic ones
("Documents", "Data", "Files"), and inconsistent patterns within a
collection. Consistency makes Skills easier to reference, understand at a
glance, organize and search, and keeps the library professional.

### Writing effective descriptions

The `description` enables discovery: each Skill has exactly one, and
agents use it to choose the right Skill from potentially 100+ available,
while SKILL.md holds the implementation. Include both what the Skill
does and specific triggers/contexts for when to use it, with key terms.

**Always write in third person** — the description is injected into the
system prompt and inconsistent point of view can cause discovery problems.
Good: "Processes Excel files and generates reports". Avoid: "I can help
you process Excel files", "You can use this to process Excel files".

Effective (PDF Processing, Excel Analysis, Git Commit Helper):

- "Extract text and tables from PDF files, fill forms, merge documents.
  Use when working with PDF files or when the user mentions PDFs, forms,
  or document extraction."
- "Analyze Excel spreadsheets, create pivot tables, generate charts. Use
  when analyzing Excel files, spreadsheets, tabular data, or .xlsx files."
- "Generate descriptive commit messages by analyzing git diffs. Use when
  the user asks for help writing commit messages or reviewing staged changes."

Avoid vague: "Helps with documents", "Processes data", "Does stuff with files".

### Progressive disclosure

SKILL.md is an overview pointing to detailed materials as needed, like a
table of contents (see [How Skills work](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)).
Keep the SKILL.md body **under 500 lines**; split into separate files
when approaching that limit. A basic Skill is just SKILL.md; a grown one
bundles reference files and scripts agents load or execute only when
needed, at no context cost until read.

Three patterns (full examples in `anthropic-best-practices-examples.md`, same folder):

1. **High-level guide with references** — quick start in SKILL.md, links
   to FORMS.md / REFERENCE.md / EXAMPLES.md loaded only when needed.
2. **Domain-specific organization** — one reference file per domain
   (e.g. BigQuery `reference/finance.md`, `sales.md`, `product.md`,
   `marketing.md`) so irrelevant schemas never load; SKILL.md lists them
   and shows grep searches per file.
3. **Conditional details** — basic content inline, advanced content linked
   (e.g. DOCX creation via docx-js inline; REDLINING.md / OOXML.md read
   only for tracked changes or OOXML details).

**Keep references one level deep from SKILL.md.** Agents may partially
read files referenced from other referenced files (e.g. `head -100`
previews), resulting in incomplete information. Link every reference file
directly from SKILL.md.

**Reference files longer than 100 lines get a table of contents** at the
top, so agents see the full scope even in partial reads and can jump to
the needed section.

## Workflows, feedback loops, and content guidelines

### Workflows for complex tasks

Break complex operations into clear sequential steps. For particularly
complex workflows, provide a checklist the agent copies into its response
and checks off as it progresses. Works with or without code: a research
synthesis workflow (read sources → identify themes → cross-reference
claims → structured summary → verify citations, looping back if citations
are incomplete) and a PDF form workflow (analyze → map fields → validate
→ fill → verify, looping back if verification fails) are worked in the
`anthropic-best-practices-examples.md`. Clear steps prevent skipping critical validation.

### Feedback loops

Common pattern: **run validator → fix errors → repeat**. Without code,
the "validator" can be a reference document (draft per STYLE_GUIDE.md,
review against its checklist, revise, re-review, only proceed when all
requirements are met). With code, validate immediately after editing,
fix and re-validate on failure, and only proceed when validation passes
before rebuilding and testing. Worked examples in `anthropic-best-practices-examples.md`.

### Avoid time-sensitive information

Don't write "If you're doing this before August 2025, use the old API.
After August 2025, use the new API" — it becomes wrong. Instead, put the
current method in the main content ("Use the v2 API endpoint:
`api.example.com/v2/messages`") and history in a collapsed "Old
patterns" section (e.g. "Legacy v1 API (deprecated 2025-08): the v1 API
used `api.example.com/v1/messages`; this endpoint is no longer
supported"), which gives historical context without cluttering the main
content.

### Use consistent terminology

Choose one term and use it throughout: always "API endpoint", "field",
"extract" — not a mix of "URL/API route/path", "box/element/control",
"pull/get/retrieve". Consistency helps agents understand and follow
instructions.

## Common patterns

- **Template pattern** — provide output templates, strictness matched to
  need: "ALWAYS use this exact template structure" for strict formats
  (API responses, data formats), or "a sensible default format, use your
  best judgment, adjust sections as needed" when adaptation is useful.
- **Examples pattern** — where output quality depends on seeing examples,
  give input/output pairs as in regular prompting (e.g. commit messages:
  `feat(auth): …`, `fix(reports): …`, `chore: …`, then the style rule).
  Examples show desired style and detail better than descriptions alone.
- **Conditional workflow pattern** — guide decision points: determine the
  type, then branch (creating new content → creation workflow; editing
  existing → editing workflow with validate-after-each-change). If
  workflows grow large, push them into separate files and tell the agent
  which to read for the task at hand.

Full templates and examples are in `anthropic-best-practices-examples.md`.

## Evaluation and iteration

**Build evaluations before writing extensive documentation**, so the
Skill solves real problems rather than imagined ones: (1) identify gaps
by running representative tasks without a Skill, (2) create three
scenarios testing those gaps, (3) measure the baseline without the Skill,
(4) write minimal instructions to address the gaps and pass evaluations,
(5) iterate against the baseline. Evaluations (skills / query / files /
expected_behavior) are the source of truth for effectiveness; Anthropic
provides no built-in runner, so build your own.

**Develop iteratively with the agent**: Agent A helps create and refine
the Skill, a fresh Agent B tests it on real tasks. Create by doing a task
without a Skill and noting repeatedly supplied context, identifying the
reusable pattern, asking Agent A to capture it (agents know the format
natively — no special prompt needed), reviewing for conciseness,
improving information architecture, testing with Agent B, and iterating
on observed struggles. For existing Skills, alternate A/B on real
workflows: observe B (e.g. it forgot to filter test accounts), bring the
observation and current SKILL.md to A, apply its fix (more prominent rule,
"MUST" language), retest. Gather team feedback: does it activate when
expected, are instructions clear, what's missing?

**Observe navigation**: unexpected exploration paths suggest unintuitive
structure; missed references need more explicit links; a file read
repeatedly may belong in SKILL.md; a never-accessed file may be
unnecessary or poorly signaled. Name and description are critical —
agents use them to decide whether to trigger the Skill.

Full process and evaluation format are in `anthropic-best-practices-evaluation-and-code.md`.

## Anti-patterns to avoid

- **Windows-style paths**: always forward slashes, even on Windows
  (`scripts/helper.py`, `reference/guide.md`, never `scripts\helper.py`).
  Unix-style paths work on all platforms; backslashes error on Unix.
- **Too many options**: don't present multiple approaches unless
  necessary ("pypdf, or pdfplumber, or PyMuPDF, or pdf2image, or…").
  Provide a default with an escape hatch: "Use pdfplumber for text
  extraction. For scanned PDFs requiring OCR, use pdf2image with
  pytesseract instead."

## Skills with executable code

Skip if the Skill is markdown-only. In brief (`anthropic-best-practices-evaluation-and-code.md` has the rest):

- **Solve, don't punt**: scripts handle errors explicitly (create a
  missing file, fall back on permission errors) instead of failing for
  the agent to figure out. Justify constants — no "voodoo constants"
  (`REQUEST_TIMEOUT = 30` with a reason, not `TIMEOUT = 47`).
- **Provide utility scripts**: more reliable than generated code, save
  tokens and time, ensure consistency. State whether to **execute** a
  script (most common, preferred) or **read it as reference**.
- **Use visual analysis**: render inputs to images and let the agent
  analyze layout visually.
- **Verifiable intermediate outputs**: plan-validate-execute — create a
  structured plan file (e.g. `changes.json`), validate it with a script,
  then execute and verify. For batch, destructive, complex, or
  high-stakes work; make validation errors verbose and specific.
- **Package dependencies**: claude.ai can install from npm/PyPI/GitHub;
  the Anthropic API has no network access and no runtime installation.
  List required packages in SKILL.md and verify availability in the
  [code execution tool documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool).
  Never assume tools are installed — give the explicit install command.
- **Runtime environment**: filesystem, bash, and code execution (see
  [The Skills architecture](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#the-skills-architecture)).
  Metadata
  pre-loaded; files read on demand; scripts executed without loading
  their contents (only output costs tokens); large references cost
  nothing until read. Name files descriptively (`form_validation_rules.md`,
  not `doc2.md`), organize by domain, bundle comprehensive resources,
  prefer scripts for deterministic operations, and test file access
  patterns with real requests.
- **MCP tool references**: always fully qualified `ServerName:tool_name`
  (e.g. `BigQuery:bigquery_schema`, `GitHub:create_issue`) to avoid
  "tool not found" errors, especially with multiple MCP servers.

## Checklist for effective Skills

Before sharing a Skill, verify:

**Core quality**
- [ ] Description is specific, includes key terms, and says both what the
  Skill does and when to use it
- [ ] SKILL.md body is under 500 lines; additional details in separate files
- [ ] No time-sensitive information (or in an "old patterns" section)
- [ ] Consistent terminology throughout
- [ ] Examples are concrete, not abstract
- [ ] File references are one level deep; progressive disclosure used appropriately
- [ ] Workflows have clear steps

**Code and scripts**
- [ ] Scripts solve problems rather than punt to the agent; error handling explicit and helpful
- [ ] No "voodoo constants" — all values justified
- [ ] Required packages listed and verified as available; scripts clearly documented
- [ ] No Windows-style paths (all forward slashes)
- [ ] Validation/verification steps for critical operations; feedback loops for quality-critical tasks

**Testing**
- [ ] At least three evaluations created
- [ ] Tested with Haiku, Sonnet, and Opus
- [ ] Tested with real usage scenarios; team feedback incorporated (if applicable)

## Detail Files

- `~/workspace/custom-skills/superpowers-writing-skills/references/anthropic-best-practices-examples.md` — full worked
  examples: progressive-disclosure patterns 1–3, research-synthesis and
  PDF-form workflows, feedback loops with and without code, strict and
  flexible templates, input/output examples, conditional workflow. Open
  with `muse.read` when drafting one of those structures.
- `~/workspace/custom-skills/superpowers-writing-skills/references/anthropic-best-practices-evaluation-and-code.md` — full
  evaluation-first process and JSON format, Agent A/B iterative
  development, navigation observation, and executable-code guidance
  (solve-don't-punt, utility scripts, visual analysis,
  plan-validate-execute, dependencies, runtime, MCP references). Open
  with `muse.read` when setting up evaluations, iterating with a test
  agent, or writing bundled scripts.
