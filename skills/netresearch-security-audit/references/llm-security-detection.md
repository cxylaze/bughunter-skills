<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# LLM Security — Detection Commands and Config Audits

Detail file for [`llm-security.md`](llm-security.md). Open when running an actual audit: it holds the grep/awk/jq detection patterns for LLM01–LLM10 and the scripted checks for SKILL.md, AGENTS.md/CLAUDE.md, MCP configs, hooks, and tool-permission settings.

## LLM01:2025 - Prompt Injection

```bash
# Skills that ingest external content without segregation instructions
grep -rn "WebFetch\|WebSearch\|curl\|wget" SKILL.md AGENTS.md
# Then verify the same file contains segregation/boundary instructions
grep -rn "untrusted\|UNTRUSTED\|segregat\|DATA.*not.*INSTRUCTION" SKILL.md AGENTS.md

# Skills with no input validation language
grep -rL "ignore.*instruction\|treat.*as.*data\|untrusted\|validation\|sanitiz" skills/*/SKILL.md
```

## LLM02:2025 - Sensitive Information Disclosure

```bash
# Hardcoded secrets in agent config files (POSIX ERE — [[:space:]], not backslash-s)
grep -rniE "(api[_-]?key|secret[_-]?key|password|token|bearer)[[:space:]]*[:=][[:space:]]*['\"][A-Za-z0-9+/=_-]{8,}" \
  SKILL.md AGENTS.md CLAUDE.md .claude/

# AWS-style keys
grep -rnE 'AKIA[0-9A-Z]{16}' SKILL.md AGENTS.md CLAUDE.md .claude/

# Private keys
grep -rnl 'BEGIN.*PRIVATE KEY' SKILL.md AGENTS.md CLAUDE.md .claude/

# Skills that read known secret file paths
grep -rnE '\.(env|pem|key|p12|pfx)|credentials|secrets\.(yml|yaml|json)' \
  skills/*/SKILL.md AGENTS.md

# JWT tokens
grep -rnE "eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}" SKILL.md AGENTS.md CLAUDE.md
```

## LLM03:2025 - Supply Chain

```bash
# Unpinned versions in mcp.json. A line-oriented regex misses (a) args
# split across multiple JSON lines and (b) scoped packages like
# "@modelcontextprotocol/server-filesystem" which can legitimately contain
# an "@" without a version. Prefer jq so the document is parsed:
jq -r '
  (.mcpServers // {})
  | to_entries[]
  | .key as $name
  | (.value.args // [])
  | .[]
  # Only look at strings that are plausible npm package identifiers:
  # start with @scope/... or a lowercase letter/digit. This excludes
  # flags ("-y", "--latest") and filesystem paths ("/home/…", "./foo").
  | select(type == "string" and test("^@[a-z0-9][a-z0-9._-]*/|^[a-z0-9][a-z0-9._-]*"))
  | select(test("@latest$")                # explicitly @latest
        or (test("@[0-9]") | not))          # OR no @<version> suffix
  | "\($name): unpinned package arg \(.)"
' mcp.json .claude/mcp.json 2>/dev/null
# The jq path above parses the document. If jq is unavailable, a tight
# grep fallback for single-line configs — only matches quoted strings
# that look like npm package identifiers (not flags / paths / URLs):
grep -rhoE '"(@[a-z0-9][a-z0-9._-]*/[a-z0-9][a-z0-9._/-]*|[a-z0-9][a-z0-9._-]*)(@latest)?"' \
  mcp.json .claude/mcp.json 2>/dev/null \
  | grep -vE '@[0-9]+\.[0-9]+' | sort -u

# HTTP (non-HTTPS) MCP server URLs
grep -rnE '"url":[[:space:]]*"http://' mcp.json .claude/mcp.json

# npx invocations in MCP configs — flag for review (scoped vs unscoped source)
grep -rnE '"npx"' mcp.json .claude/mcp.json

# Embedded secrets in MCP env configs (should use ${VAR} references, not literals)
grep -rnE '"(token|key|password|secret)":[[:space:]]*"[^$]' mcp.json .claude/mcp.json

# curl-pipe-to-shell patterns
grep -rnE "curl.*\|[[:space:]]*(ba)?sh" SKILL.md AGENTS.md CLAUDE.md skills/*/SKILL.md
```

## LLM04:2025 - Data and Model Poisoning

```bash
# Skills that write to shared knowledge bases without review gates
grep -rnE "Write.*(/shared|/kb|/knowledge|/docs)" skills/*/SKILL.md

# RAG configurations without source restrictions
grep -rnE "(index|embed|ingest).*all[[:space:]]+(documents|files)" skills/*/SKILL.md AGENTS.md

# Skills treating all retrieved content as authoritative
grep -rnE "treat.*as.*authoritative|trust.*all.*content" skills/*/SKILL.md AGENTS.md
```

## LLM05:2025 - Improper Output Handling

```bash
# Unrestricted Bash access in skills
grep -rnE 'allowed-tools:.*Bash\(\*\)' skills/*/SKILL.md AGENTS.md

# Bash with no command restrictions. We need to inspect each tool entry
# individually — a simple `grep -v 'Bash('` would drop lines that MIX scoped
# and unscoped Bash (e.g. "Bash(git status), Bash, Read"), which is exactly
# the dangerous case we want to catch. The Claude Code format is
# space-separated; other harnesses use commas. Tokenize on both at top level,
# respecting parentheses so "Bash(git status)" stays one token.
awk '
  /allowed-tools:/ {
    sub(/.*allowed-tools:[[:space:]]*/, "")
    line = $0; depth = 0; token = ""
    for (i = 1; i <= length(line); i++) {
      c = substr(line, i, 1)
      if (c == "(")      { depth++; token = token c }
      else if (c == ")") { depth--; token = token c }
      else if (depth == 0 && (c == "," || c == " ")) {
        if (token == "Bash") {
          print FILENAME ":" FNR ": unconstrained Bash — " $0
          token = ""; break
        }
        token = ""
      } else { token = token c }
    }
    if (token == "Bash") print FILENAME ":" FNR ": unconstrained Bash — " $0
  }
' skills/*/SKILL.md

# Auto-execute patterns
grep -rniE 'run.*immediately|execute.*automatically|auto.?run' skills/*/SKILL.md AGENTS.md

# Skills that Write + Bash without review language
grep -rlE 'allowed-tools:.*Write.*Bash|allowed-tools:.*Bash.*Write' skills/*/SKILL.md

# String interpolation in query/command patterns
grep -rnE '\$\{.*\}.*SELECT|SELECT.*\$\{' skills/*/SKILL.md AGENTS.md
```

## LLM06:2025 - Excessive Agency

```bash
# Skills with unrestricted Bash access
grep -rnE 'Bash\(\*\)' skills/*/SKILL.md AGENTS.md .claude/settings*

# Skills with more tools than likely needed. Don't naively split on spaces —
# `Bash(git status)` is a single tool but contains a space. awk walks the
# string and respects parentheses. Read files directly so FILENAME/FNR are
# meaningful (piping through grep would make FILENAME the literal "-").
awk '
  /allowed-tools:/ {
    raw = $0
    sub(/.*allowed-tools:[[:space:]]*/, "", raw)
    n = 0; depth = 0; token = ""
    for (i = 1; i <= length(raw); i++) {
      c = substr(raw, i, 1)
      if (c == "(")      { depth++; token = token c }
      else if (c == ")") { depth--; token = token c }
      else if (depth == 0 && (c == "," || c == " ")) {
        if (token ~ /[A-Za-z]/) n++
        token = ""
      } else { token = token c }
    }
    if (token ~ /[A-Za-z]/) n++
    if (n > 6) print FILENAME ":" FNR ": " n " tools — " $0
  }
' skills/*/SKILL.md

# hooks.json presence + shape. Guard the jq check so we do not emit a second
# "declares no event handlers" warning when the file is simply missing.
if [ ! -f .claude/hooks.json ]; then
  echo "WARNING: No .claude/hooks.json found"
elif ! jq -e '.hooks | objects | to_entries | length > 0' .claude/hooks.json >/dev/null 2>&1; then
  echo "WARNING: .claude/hooks.json exists but declares no event handlers"
fi

# Skills with write + network access (high privilege combination)
grep -lE "allowed-tools:.*Write" skills/*/SKILL.md | xargs grep -lE "WebFetch|WebSearch|Bash"

# Skills missing human approval language
grep -rLE "ask.*user|confirm|approval|human.*review|MUST NOT" skills/*/SKILL.md
```

## LLM07:2025 - System Prompt Leakage

```bash
# Secrets in agent configuration files
grep -rniE "(password|passwd|secret|token|bearer|api[_-]?key)[[:space:]]*[:=][[:space:]]*\S+" \
  CLAUDE.md AGENTS.md skills/*/SKILL.md .claude/

# Internal URLs
grep -rnE "https?://[a-z0-9.-]*(internal|corp|local|private|intranet)" \
  CLAUDE.md AGENTS.md skills/*/SKILL.md

# JWT tokens in configuration. Use the same two-segment pattern as LLM02 so
# results are consistent across sections (the single-segment form matches any
# base64 string starting with "eyJ" and is noisy).
grep -rnE 'eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}' CLAUDE.md AGENTS.md skills/*/SKILL.md

# Security controls that rely solely on prompt instructions
grep -rniE "IMPORTANT:.*never|CRITICAL:.*do not|RULE:.*must not" skills/*/SKILL.md | \
  grep -viE "allowed-tools|hooks"

# IP addresses or internal hostnames. POSIX ERE does not support \d — use
# explicit character classes.
grep -rnE '(10\.[0-9]+\.[0-9]+\.[0-9]+|172\.(1[6-9]|2[0-9]|3[01])\.[0-9]+\.[0-9]+|192\.168\.[0-9]+\.[0-9]+)' \
  CLAUDE.md AGENTS.md skills/*/SKILL.md
```

## LLM08:2025 - Vector and Embedding Weaknesses

```bash
# RAG/vector configurations without access control language
grep -rniE "(vector|embed|rag|retriev)" skills/*/SKILL.md | \
  grep -viE "access.?control|scope|tenant|permission|filter"

# Skills ingesting documents without validation
grep -rniE "(ingest|index|embed).*all[[:space:]]+(files|documents)" skills/*/SKILL.md

# Multi-tenant vector stores without isolation
grep -rniE "shared.*knowledge|shared.*vector|all.*teams" skills/*/SKILL.md AGENTS.md
```

## LLM09:2025 - Misinformation

```bash
# Audit skills without verification language
grep -rLE "verify|confirm|evidence|line.?number|exact.*path|code.*snippet" \
  skills/*/SKILL.md | xargs grep -liE "audit|security|vulnerab"

# Skills that may produce unverified findings
grep -rniE "report.*all.*vulnerabilit|find.*all.*issue" skills/*/SKILL.md | \
  grep -viE "verify|confirm|evidence"
```

## LLM10:2025 - Unbounded Consumption

```bash
# Skills that read everything without limits
grep -rniE "read.*all.*files|every.*file|entire.*codebase" skills/*/SKILL.md AGENTS.md

# Missing resource management language
grep -rLE "limit|bound|truncat|relevant.*only|efficien" skills/*/SKILL.md | \
  xargs grep -liE "read|fetch|load|ingest"

# Skills without file size or count limits
grep -rniE "allowed-tools:.*Read" skills/*/SKILL.md | \
  xargs grep -rLE "large.*file|offset|limit|section"
```

## Auditing AI Agent Configurations

### Auditing SKILL.md Files

SKILL.md files define an agent skill's behavior, tool access, and operational boundaries. They are the primary security surface for AI agent configurations.

**Key audit checks:**

```bash
# 1. Check allowed-tools for least privilege
grep -n "allowed-tools:" skills/*/SKILL.md
# For each skill, verify that every listed tool is necessary for the skill's purpose.
# Flag: Bash(*), Write + WebFetch combos, tools unused by the skill's stated function.

# 2. Check for hardcoded secrets
grep -rniE "(api[_-]?key|password|token|secret|bearer)[[:space:]]*[:=][[:space:]]*['\"]?[A-Za-z0-9+/=_-]{8,}" \
  skills/*/SKILL.md

# 3. Verify external content handling
for skill in skills/*/SKILL.md; do
  if grep -qE "WebFetch|WebSearch|curl" "$skill"; then
    if ! grep -qiE "untrusted|segregat|DATA.*not.*INSTRUCTION" "$skill"; then
      echo "WARNING: $skill fetches external content without segregation instructions"
    fi
  fi
done

# 4. Check for input validation instructions
for skill in skills/*/SKILL.md; do
  if ! grep -qiE "ignore.*instruction|treat.*as.*data|valid|sanitiz" "$skill"; then
    echo "NOTE: $skill lacks explicit input validation instructions"
  fi
done

# 5. Verify resource management
for skill in skills/*/SKILL.md; do
  if grep -qE "Read" "$skill" && ! grep -qiE "limit|relevant|efficien|targeted" "$skill"; then
    echo "NOTE: $skill has Read access without resource management guidance"
  fi
done
```

### Auditing AGENTS.md / CLAUDE.md

AGENTS.md and CLAUDE.md provide project-level agent configuration. They apply to all skills and conversations within a project.

**Key audit checks:**

```bash
# 1. Check for embedded credentials
grep -rniE "(password|api.?key|token|secret|bearer)[[:space:]]*[:=][[:space:]]*\S+" AGENTS.md CLAUDE.md

# 2. Check for internal URLs and infrastructure details
grep -rnE "https?://[a-z0-9.-]*(internal|corp|local|priv)" AGENTS.md CLAUDE.md
grep -rnE '(10\.[0-9]+\.[0-9]+|172\.(1[6-9]|2[0-9]|3[01])\.|192\.168\.)' AGENTS.md CLAUDE.md

# 3. Verify security instructions are present
for file in AGENTS.md CLAUDE.md; do
  [ -f "$file" ] || continue
  missing=""
  grep -qiE "secret|credential|sensitive" "$file" || missing="$missing credential-handling"
  grep -qiE "untrusted|external.*content|injection" "$file" || missing="$missing injection-prevention"
  grep -qiE "permission|least.?privilege|restrict" "$file" || missing="$missing access-control"
  [ -n "$missing" ] && echo "WARNING: $file missing security topics:$missing"
done

# 4. Check for overly permissive directives
grep -rniE "do anything|no restrict|full access|override.*safety" AGENTS.md CLAUDE.md
```

### Auditing MCP Server Configurations

MCP server configurations define external tools available to the agent. They are a critical supply chain and privilege surface.

**Key audit checks:**

```bash
# 1. Check for version pinning. Quick check only — it cannot parse
# multi-line args; prefer the jq check under LLM03 above.
# Extract package names and check for @version patterns
grep -oE '"[^"]*@[^"]*"' .claude/mcp.json mcp.json 2>/dev/null | \
  grep -vE "@[0-9]+\.[0-9]+\.[0-9]+" && echo "WARNING: Unpinned MCP packages found"

# 2. Verify server sources
grep -oE '"@[^"]*/' .claude/mcp.json mcp.json 2>/dev/null | sort -u
# Verify each org is trusted. Flag unknown organizations.

# 3. Check for embedded credentials
grep -rnE "\"(token|key|password|secret)\":[[:space:]]*\"[^$\{]" .claude/mcp.json mcp.json 2>/dev/null
# All credentials should use ${ENV_VAR} references.

# 4. Check for overly broad filesystem access
grep -rnE '"/"|"/home"|"/etc"|"/var"' .claude/mcp.json mcp.json 2>/dev/null
# Filesystem MCP servers should be scoped to project directories only.

# 5. Check for insecure transport
grep -rnE '"url":[[:space:]]*"http://' .claude/mcp.json mcp.json 2>/dev/null
```

### Auditing Hook Definitions

Hooks provide external enforcement of security policies, complementing prompt-based instructions with actual blocking or approval gates.

**Key audit checks:**

```bash
# 1. Check hooks.json exists and declares handlers. The schema is
# event-keyed ({"hooks": {"PreToolUse": [...]}}), so test the object,
# not an array form.
if [ ! -f .claude/hooks.json ]; then
  echo "WARNING: No hooks.json found - no external safety enforcement"
elif ! jq -e '.hooks | objects | to_entries | length > 0' .claude/hooks.json >/dev/null 2>&1; then
  echo "WARNING: hooks.json exists but declares no event handlers"
fi

# 2. Verify coverage of dangerous operations in inline hook commands.
# Script-based hooks keep their patterns in the script, not hooks.json,
# so a NOTE here is expected for them — check 3 audits those scripts.
dangerous_patterns=("rm -rf" "DROP TABLE" "git push.*force" "curl.*|.*sh" "chmod 777" "mkfs" "dd if=")
for pattern in "${dangerous_patterns[@]}"; do
  if ! grep -q "$(echo "$pattern" | sed 's/[.*]/\\&/g')" .claude/hooks.json 2>/dev/null; then
    echo "NOTE: hooks.json does not cover pattern: $pattern"
  fi
done

# 3. Hook coverage is driven by the external commands the hooks launch (the
# real Claude Code schema has no inline `pattern` / `action` fields — those
# live inside the hook script). Audit the scripts themselves:
jq -r '.. | .command? // empty' .claude/hooks.json 2>/dev/null | sort -u | while read -r cmd; do
  [ -z "$cmd" ] && continue
  # Resolve ${CLAUDE_PLUGIN_ROOT} / ${CLAUDE_SKILL_DIR} to the repo root for audit.
  # Pick the FIRST token that looks like a script (.py/.sh/.js/.rb/.ts)
  # rather than the last — the script path can appear before trailing args
  # (e.g., "python3 scripts/foo.py --verbose").
  script=$(echo "$cmd" \
    | awk '{for(i=1;i<=NF;i++) if($i ~ /\.(py|sh|js|rb|ts|mjs|cjs)$/) {print $i; exit}}' \
    | sed 's|\${CLAUDE_[A-Z_]*}|.|')
  [ -z "$script" ] && continue   # shell builtin or embedded command, not a script
  [ -r "$script" ] || { echo "MISSING: hook script $script not readable"; continue; }
  # Flag scripts that do nothing (no exit-2 path) — they cannot block:
  grep -qE 'sys\.exit\(2\)|exit[[:space:]]+2\b' "$script" \
    || echo "WARNING: $script never exits 2 — it cannot block a tool call"
done

# 4. Dangerous shell constructs inside hook commands themselves.
# Use word-boundary alternation so "rm …" and "eval …" at the start of a
# command are caught (requiring a leading space would miss them).
jq -r '.. | .command? // empty' .claude/hooks.json 2>/dev/null \
  | grep -iE '(^|[[:space:]])(curl|wget|eval|rm)([[:space:]]|$)|\|[[:space:]]*(ba)?sh' \
  && echo "WARNING: Hook commands themselves contain potentially dangerous constructs"
```

### Auditing Tool Permission Settings

Settings files define the global permission scope for tools available to the agent.

**Key audit checks:**

```bash
# 1. Check .claude/settings for permission scope
if [ -f .claude/settings.json ]; then
  echo "=== Tool Permissions ==="
  grep -A5 "allowed" .claude/settings.json
  grep -A5 "denied" .claude/settings.json
fi

# 2. Verify Bash permissions follow least privilege
grep -rnE "Bash\(\*\)|\"Bash\"" .claude/settings.json .claude/settings.local.json 2>/dev/null && \
  echo "WARNING: Unrestricted Bash access in settings"

# 3. Check for overly permissive tool grants. `grep -c "allowed"` would
# count matching lines, not tools — use jq to count entries under
# permissions.allow so one-tool-per-line and one-line-many-tools both work.
count=$(jq -r '(.permissions.allow // []) | length' .claude/settings.json 2>/dev/null)
if [ "${count:-0}" -gt 15 ]; then
  echo "WARNING: $count allowed tools — review for least privilege"
fi

# 4. Check for settings that disable safety features
grep -rniE "disable.*safety|skip.*hook|bypass|no.?verify" \
  .claude/settings.json .claude/settings.local.json 2>/dev/null

# 5. Verify project-level vs user-level settings
if [ -f .claude/settings.local.json ]; then
  echo "NOTE: Local settings override found - review for security policy deviations"
  diff <(grep "allowed" .claude/settings.json 2>/dev/null) \
       <(grep "allowed" .claude/settings.local.json 2>/dev/null)
fi
```

---
