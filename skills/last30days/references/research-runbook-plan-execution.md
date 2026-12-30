# Research runbook detail: plan shape, engine commands, options, appendix

Read this file from `research-runbook.md` before writing a query plan or engine command you have not run in this session, when host Reddit/shortform URLs ride along, when passing engine options, when reading YouTube/TikTok/Instagram output items, and for the Step 2.5 appendix mechanics. The runbook keeps the triggers, execution checklist, supplement budget, and appendix duty; this file keeps the full plan rules, exact shapes, and templates.

## Query plan shape and full rules (Step 0.75)

**Generate a JSON query plan for the topic.** Think about:
1. What is the user's intent? (breaking_news, product, comparison, how_to, opinion, prediction, factual, concept)
2. What subqueries would find the best content across different platforms?
3. What related angles should be searched at lower weight?

**Output a JSON plan with this shape:**

```json
{
  "intent": "breaking_news",
  "freshness_mode": "strict_recent",
  "cluster_mode": "story",
  "subqueries": [
    {
      "label": "primary",
      "search_query": "kanye west",
      "ranking_query": "What notable events involving Kanye West happened in the last 30 days?",
      "sources": ["reddit", "x", "hackernews", "youtube", "tiktok", "instagram"],
      "weight": 1.0
    },
    {
      "label": "album",
      "search_query": "kanye west bully album",
      "ranking_query": "How was Kanye West's BULLY album received?",
      "sources": ["youtube", "reddit", "tiktok", "instagram"],
      "weight": 0.8
    },
    {
      "label": "reactions",
      "search_query": "kanye west bully review reaction",
      "ranking_query": "What are the reviews and reactions to Kanye West's BULLY?",
      "sources": ["youtube", "tiktok", "reddit"],
      "weight": 0.6
    }
  ]
}
```


**Rules for your plan:**
- Emit 1 to 4 subqueries (more for multi-faceted topics, fewer for simple ones)
- **Primary: include every applicable source from `ACTIVE_SOURCES_LIST`.** Preserve X whenever it is active. Keep active Reddit and YouTube. Never add unavailable sources. Leave out only `grounding`, `corpus`, `perplexity` (engine-attached), `amazon` / `meta_ads` (`--search`, Steps 0.5e / 0.5f), and explicit omissions. Name `linkedin` only for professional topics (company, working person, industry, tech); if on only via treg, unnamed means off. For a company or the person who leads it, name `jobs` (unlisted) plus top-level `jobs_queries`: 2-4 product or team terms, not the company name.
- Above quick depth an unplanned source is added to the primary subquery if runnable (skip Trustpilot when `trustpilot_can_run` is false). Explicit exclusions win. To skip digg, arxiv, techmeme, news_rss, bluesky, truthsocial, stocktwits, linkedin, dripstack, trendshift, devto, v2ex, juejin, bilibili, douyin, weibo, zhihu, fxmacrodata, telegram, trustpilot or podcasts, omit it throughout and set top-level `"omit_sources": ["arxiv"]`. Honor user requests.
- `search_query` should be concise and keyword-heavy - match how content is TITLED on platforms
- `ranking_query` should read like a natural language question
- **X disambiguation:** express your disambiguation intent in `ranking_query` (e.g., "What are people saying about Rome the city in Italy, not AS Roma or Rome Odunze?") — do not phrase-quote `search_query` for X or invent X operators; the engine handles X query compilation internally.
- For collision-prone people, set `"person_identity_anchors"` to bare verified org names (`["Digg"]`); for an org whose first word also names others, its full name (`["Pace Capital"]`; never a descriptor like `Stripe payments`). Evidence must name one. Only the X subject is exempt.
- For Polymarket, set `"polymarket_hints": {"kind": "team", "aliases": ["San Francisco 49ers"], "related": [{"name": "...", "relation": "player"}]}` when you know the subject. `kind`: team, company, person, product, or other; `team` keeps its title odds even when low. `aliases` name the same subject (Formula 1 → "F1", Claude Code → "Claude"). `related`: people or products tied to it right now (`relation` player, person, or product), e.g. the Warriors' stars and current rookie; they count only when leading a race. Unsure who? Check your Step 0.55 WebSearch. At most 5 each.
- **DISAMBIGUATION (mandatory for collision-prone names).** When the topic name is a common word or has non-product meanings ("Loom" = weaving tool, "Tella" = soccer player), or is a PERSON whose name collides with other public figures or common words, anchor the `search_query` with a SPECIFIC named entity you resolved in Step 0.5 / 0.55 (a company, product or firm, not a generic domain word), in EVERY subquery and in the `ranking_query`. Examples: `"kevin rose digg founder"` not `"kevin rose"` (collides with Kevin Warsh / Leon Rose / Kevin Hart); `"lan xuezhao basis set ventures"` not `"lan xuezhao"` (collides with "Lanzhou" food, cdrama edits); `"trevin chow compound engineering"` not `"trevin chow"` (collides with Trevin Wax / Trevin Brown); `"tella screen recording"` not `"tella"`. The `ranking_query` carries the same anchor: `"ranking_query": "What has Kevin Rose, founder of Digg, been doing in the last 30 days?"`, not a bare `"...Kevin Rose..."`. Globally unambiguous names (Kanye West, Nvidia, Peter Steinberger/OpenClaw) need no anchor.
- **For comparison queries**, each main-entity subquery should include TOPIC_A's product category: "tella screen recorder review" not just "tella review".
- NEVER include temporal phrases in search_query: no "last 30 days", "recent", month names, year numbers
- NEVER include meta-research phrases: no "news", "updates", "public appearances"
- Keep `search_query` and `ranking_query` neutral. Include an answer, price, number, sentiment, verdict, or winner only if the user specified it.
- Preserve exact proper nouns and entity strings from the topic
- For comparison ("X vs Y"): create the host query plan for TOPIC_A only, following `comparison.md`; peer sub-runs plan independently. Keep peer targeting in `--competitors-plan` and head-to-head WebSearch supplements in the comparison flow.
- For product queries: route to YouTube (reviews), Reddit (discussions), TikTok (demos)
- For predictions: include Polymarket in sources
- For how_to: prioritize YouTube (tutorials) and Reddit (guides)
- Primary subquery weight = 1.0, secondary = 0.6-0.8, peripheral = 0.3-0.5

**Available sources (include every active one in the primary subquery):** use `ACTIVE_SOURCES_LIST`, normally reddit, x, youtube, podcasts, tiktok, instagram, hackernews and polymarket. Omit inactive sources. Optional sources include bluesky, truthsocial, threads and pinterest. Grounding requires a Brave/Exa/Serper key, Digg requires `digg-pp-cli` on PATH. For explicit FXMacroData requests add `fxmacrodata` to `--search` (keyless USD, otherwise `FXMACRODATA_API_KEY`). Add `v2ex` for Chinese developer discussion and `juejin` (掘金) for articles. On explicit request include `bilibili` (哔哩哔哩), `douyin` (抖音), `weibo` (微博), or `zhihu` (知乎) in the full `--search` list. `amazon` and `meta_ads` go in `--search`, not the plan (Step 0.5e / 0.5f)

**Intent → freshness_mode mapping:**
- breaking_news, prediction → `strict_recent`
- concept, how_to → `evergreen_ok`
- everything else → `balanced_recent`

**Intent → cluster_mode mapping:**
- breaking_news → `story`
- comparison, opinion → `debate`
- prediction → `market`
- how_to → `workflow`
- everything else → `none`

Store your plan as `QUERY_PLAN_JSON` - you'll pass it to the script in the next step.

---

## Engine command templates (Step 1)

Put only the parsed topic in `{TOPIC}` and pass engine flags separately. Choose a quoted heredoc delimiter absent from the topic's lines. Never evaluate raw slash input or use shell `$ARGUMENTS`.

For research topics matching administrative commands (for example `setup`), add `--research-only` to treat the topic as text. Omit it for explicitly requested administrative actions and follow their runtime flow.

```bash
# SKILL_DIR is already bound to the directory containing the loaded root SKILL.md.
# Never rebind it to this reference directory or search other installations.

if [ ! -f "$SKILL_DIR/scripts/last30days.py" ]; then
  echo "ERROR: scripts/last30days.py not found under SKILL_DIR=$SKILL_DIR" >&2
  echo "Re-check SKILL_DIR against the root SKILL.md loaded by the host; never use a reference directory." >&2
  exit 1
fi

# Keep the quoted heredoc outside command substitution: macOS Bash 3.2
# can misparse apostrophes/backticks in a heredoc nested inside $(...).
IFS= read -r -d '' RESEARCH_TOPIC <<'TOPIC_EOF' || true
{TOPIC}
TOPIC_EOF
# read reaches EOF without a NUL delimiter; drop the heredoc's final newline.
RESEARCH_TOPIC=${RESEARCH_TOPIC%$'\n'}
"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" "$RESEARCH_TOPIC" --emit=compact --save-dir="${LAST30DAYS_MEMORY_DIR}" --save-suffix=v3
```

**If you ran Steps 0.55 and 0.75 (agent planning), replace the engine invocation above with this command and add the targeting flags before the heredoc:**

```bash
# --plan - reads JSON from stdin. The quoted delimiter keeps apostrophes,
# dollar signs, and backticks literal without a temporary file or cleanup.
# Choose a delimiter that does not occur as a line in the JSON.
"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" "$RESEARCH_TOPIC" --emit=compact --save-dir="${LAST30DAYS_MEMORY_DIR}" --save-suffix=v3 --plan - <<'PLAN_EOF'
{QUERY_PLAN_JSON_FROM_STEP_0.75}
PLAN_EOF
```

When 2b or 2c finds URLs, send one JSON object containing the plan and evidence. Include each used source's matching flag and field. Serialize each value as JSON. Choose a quoted delimiter absent from the data. Omit unused flags and fields together. With one stdin flag, send its bare JSON as above.

```bash
"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" "$RESEARCH_TOPIC" --emit=compact --save-dir="${LAST30DAYS_MEMORY_DIR}" --save-suffix=v3 --plan - --reddit-threads - --shortform-urls - <<'INPUT_EOF'
{
  "plan": {QUERY_PLAN_JSON_FROM_STEP_0.75},
  "reddit_threads": {"schema":"last30days-reddit-threads/1","topic":"{TOPIC}","threads":[{"url":"{THREAD_URL}"}]},
  "shortform_urls": {"schema":"last30days-shortform-urls/1","topic":"{TOPIC}","urls":[{"url":"{POST_URL}"}]}
}
INPUT_EOF
```

Run this block directly in the shell tool. Avoid `bash -lc '...'` and `zsh -lc '...'` wrappers. An apostrophe in the heredoc can close the wrapper's quotes and trigger `zsh: unmatched "`.

Add the runbook's resolved targeting flags before the heredoc, using the stored values (`RESOLVED_HANDLE`, `RESOLVED_SUBREDDITS`, `RESOLVED_DEDICATED_SUBREDDITS`, `RESOLVED_HASHTAGS`, `RESOLVED_TIKTOK_CREATORS`, `RESOLVED_IG_CREATORS`, `RESOLVED_GITHUB_USER`, `RESOLVED_GITHUB_REPOS`, `RESOLVED_TRUSTPILOT_DOMAIN`), plus `--devto-tags`, `--ticker`, `--company`, `--jobs-board`, and `--podcast-channels` (at most 3 `@handle` or `UC...` IDs, single-topic only). Omit any flag whose value was not resolved.

**For local engine research, if you skipped Steps 0.55 and 0.75 (no WebSearch -- OpenClaw, Codex, etc.), add:**
- `--auto-resolve` (the engine will use Brave/Exa/Serper to discover subreddits and context, then plans internally)

Under a detected agent host, a local engine research run with neither `--plan` nor `--auto-resolve` exits 2 (LAW 7).

**YouTube items in the output look like:** `**{video_id}** (score:N) {channel_name} [N views, N likes]`, then a title, URL, **transcript highlights** (pre-extracted quotable excerpts), and an optional full transcript in a collapsible section. **Quote the highlights directly.** Top comments (default-on once a ScrapeCreators key is set; suppress via `EXCLUDE_SOURCES=youtube_comments`) show how viewers reacted: quote them too, with their like counts. Attribute transcript quotes to the channel, comment quotes to the commenter, and count both in your synthesis and stats block.

**TikTok items in the output look like:** `**{TK_id}** (score:N) @{creator} [N views, N likes]` followed by a caption, URL, hashtags, and optional caption snippet. Count them and include them in your synthesis and stats block.

**Instagram Reels items in the output look like:** `**{IG_id}** (score:N) @{creator} (date) [N views, N likes]` followed by caption text, URL, and optional transcript. Count them and include them in your synthesis and stats block. Instagram provides unique creator/influencer perspective - weight it alongside TikTok.

---


## Engine options (Step 2 passthrough)

**Options** (passed through from user's command):
- `--days=N` → Look back N days instead of 30 (e.g., `--days=7` for weekly roundup). `--lookback-days=N` is the same flag under its explicit name
- `--as-of=YYYY-MM-DD` → End date for the lookback window; `--days` counts back from this date instead of today
- `--quick` → Faster, fewer sources (8-12 each)
- (default) → Balanced (20-30 each)
- `--deep` → Comprehensive (50-70 Reddit, 40-60 X)
- `--register={default,exec,dev,creator,eli5}` → Apply a named audience template to the standard single-topic brief. Pass the flag through to the engine; do not treat its value as topic text. Registers do not apply to JSON, discover, drill, library, or comparison output.
- `--max-results=N`, `--max-per-source=N`, `--max-source-fetches=N` → Raise the ranked-pool, per-stream, and per-source fetch caps on high-volume topics where the defaults under-cover (see issue #716)
- `--verify-freshness` / `--no-verify-freshness` → Re-check source-grounded claims after research / explicitly disable that check
- `--synthesis-file=PATH` → Markdown synthesis to embed in `--emit=html` output (HTML-as-deliverable flow)
- `--publish-password=PASS` → Shared password for `--publish-html` / `--publish`; prefer `LAST30DAYS_PUBLISH_PASSWORD` in the environment so the secret never appears in process lists
- `--debug` → Enable HTTP debug logging (troubleshooting only)
- `--store` → Persist ranked findings to the SQLite research store
- `--polymarket-keywords="kw1,kw2"` → Disambiguate Polymarket for ambiguous single-token topics ("Warriors" → `nba,gsw,golden-state`)


## Step 2.5 appendix mechanics

**Instructions:**
1. Read the saved raw file. Locate it via the engine's `[last30days] Saved output to {path}` log line, not a hardcoded path.
   - **Single-topic runs:** append to the one Markdown raw file shown by the saved-output log.
   - **Comparison runs:** locate the `[last30days] Comparison artifact set: main=...; peers=...` line. For compact/Markdown runs, append the same `## WebSearch Supplemental Results` section to every listed per-entity Markdown raw file, because the comparison synthesis draws from all of them and there is no separate merged Markdown raw file. For HTML/JSON-only artifacts, do not append Markdown text to `.html` or `.json`; keep the appendix in the Markdown raw artifacts from the source run.
2. Append a `## WebSearch Supplemental Results` section at the end of each target Markdown raw file.
3. For each WebSearch result, include one bullet in the canonical format (see Format example below).
4. Write the updated file back.

**Format example (canonical; match this shape):**

```
## WebSearch Supplemental Results

- **Flowtivity** (https://example.com/openclaw-vs-paperclip) — Side-by-side OpenClaw vs Paperclip framework comparison; concludes Paperclip solves coordination, OpenClaw solves execution.
- **Rahul Goyal** (https://example.org/hermes-review) — Honest three-way review: start with Hermes for simplicity, OpenClaw for tinkering, Paperclip only if running multiple agents.
- **Eigent** (https://example.net/openclaw-vs-hermes) — Feature-by-feature OpenClaw vs Hermes for founders; Hermes wins on self-improving skills, OpenClaw on ecosystem breadth.
```

Each bullet: `- **{Publisher}** ({url}) — {1-2 sentence excerpt of what you found}`. Publisher is the site name or author; url is the article's verbatim URL, so later readers and runs can link it. Keep each bullet on one line with no sub-bullets.

This ensures anyone reviewing the raw file sees ALL data that fed into the synthesis, not just the Python engine output.
