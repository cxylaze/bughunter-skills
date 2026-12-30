# Research runbook detail: review/ad lanes and Step 0.55 targeting

Read this file from `research-runbook.md` before deciding the Trustpilot, Amazon, or Meta Ads lanes, and for Step 0.55 positioning, host-URL, hashtag/creator/query targeting, worked examples, and comparison per-entity resolution. The runbook keeps the triggers and procedure; this file keeps the lane tests, mechanics, costs, and examples.

## Step 0.5d: Resolve Trustpilot Domain (if topic is a company/brand)

**Availability first.** Do this step only when `--diagnose` reports `trustpilot_can_run: true` (a fresh `trustpilot-pp-cli` session or a cached company record; the engine never opens a browser, so otherwise the lane skips). When it is false, skip the step: no lookup, no flag.

When TOPIC is a company, brand, or service and you want Trustpilot review evidence, resolve its review-page domain. Pages are keyed by domain (`www.thriftbooks.com`), not company name — a bare name 404s. Passing `--trustpilot-domain` (or a per-entity `trustpilot_domain` in `--competitors-plan`) activates the opt-in source for that run without `INCLUDE_SOURCES=trustpilot`.

**You usually already have it.** Step 0.55 item 6 fetches the official site — capture the bare hostname there. Otherwise one lookup covers it:

```
WebSearch("{TOPIC} official site")
```

Pass to the CLI: `--trustpilot-domain={domain}` (e.g., `--trustpilot-domain=www.thriftbooks.com`)

The flag is used verbatim and bypasses the engine's brand-shape gate, so it also unlocks Trustpilot for multi-word company names ("Stanley Steemer carpet cleaning"). For comparisons, put a per-entity `trustpilot_domain` in each PEER entity's `--competitors-plan` entry; the MAIN topic's domain must ride the outer `--trustpilot-domain` flag (the engine does not read a main-topic entry out of the plan).

**A miss is not fatal.** Without the flag, the engine resolves name to domain itself via the CLI's search **only when Trustpilot is already active** (`INCLUDE_SOURCES=trustpilot` or `--search` includes it); a headless `--auto-resolve` hint is verified but does not activate the source. Resolve the flag when the domain is in hand or the company name is ambiguous (lookalike or same-named companies): an explicit domain is the only way to guarantee the right company *and* turn the source on.

**Skip this step if:** `trustpilot_can_run` is false, TOPIC is a person, event, or abstract concept, or `EXCLUDE_SOURCES=trustpilot` is set.

Store: `RESOLVED_TRUSTPILOT_DOMAIN = {domain or empty}`

---

## Step 0.5e: Decide the Amazon Buyer-Signal Lane (if an Amazon backend is available)

**Availability first.** This lane exists only when `--diagnose` reports a non-null `amazon_backend` (`brightdata`, or `treg` once its disclosure is accepted). Then fire it for product topics, no `INCLUDE_SOURCES` opt-in needed. If null, skip it silently.

**The one question to ask:** *would recent Amazon buyer sentiment materially inform this report?* Not "is this shopping" — the test is whether buyer evidence is real evidence for this topic.

| Topic | Fires? | `--amazon-query` |
|---|---|---|
| "Weber Grills" | Yes — brand topic where review signal is core evidence | `Weber grill` |
| "best bluetooth speaker under $100" | Yes — buying question, the whole point | `bluetooth speaker` |
| "Bentgo Box" | Yes — brand line | `Bentgo lunch box` |
| "Dana Okafor" (`--employer "Okafor Kitchen"`) | Yes: her company's products | `Okafor Kitchen knives` |
| "Sam Ruiz" (his own book) | Yes | `Sam Ruiz prompt engineering book` |
| "Dana Okafor" (nothing on Amazon) | No | — |
| "Kanye West" | No — buyer reviews are noise | — |
| "the 2026 election" | No — nothing to buy | — |

**Two mechanics that matter:**

1. **The keyword is yours to choose and is often not the topic.** Map a brand or buying question to its product line using what Step 0.55 surfaced. A person topic gets Amazon only for a product they make or sell (company line, own brand, book), never their bare name.
2. **Phrase it as brand plus category, never bare brand.** A bare brand keyword lands on Amazon's ad-heavy page 1 and can miss the brand's own bestsellers — a live `Bentgo` search returned 57 competitor ads and missed the flagship, while `Bentgo lunch box` surfaced it. Say `Weber grill`, not `Weber`.

**Cost and latency:** one paid call for the product search plus one per review pull, about 4 per run. Review sampling adds 30 seconds to 2 minutes at default depth; quick depth pulls none.

Store: `AMAZON_QUERY = {product keyword or empty}` — pass as `--amazon-query="{AMAZON_QUERY}"` and add `amazon` to `--search`.

**Skip this step if:** no backend is available, the topic is a person with no product on Amazon, the topic has no consumer-product dimension, or the user set `EXCLUDE_SOURCES=amazon`.

---

## Step 0.5f: Decide the Meta Ads Lane (if a ScrapeCreators key is set)

**Availability first.** This lane exists only when `SCRAPECREATORS_API_KEY` is configured (`--diagnose` reports `has_scrapecreators`). Without it, skip this step entirely — do not mention it, do not suggest signing up mid-run.

**The one question to ask:** *is there a brand here whose own paid message is evidence?* This lane answers "what is this company paying to say right now" — its live creatives, the products it is pushing, the promo codes it is running, and what its video ads say out loud. It is not a conversation source: nothing here is what people think about the brand, only what the brand is telling them.

| Topic | Fires? | Why |
|---|---|---|
| A consumer-brand topic | Yes — the brand's own campaign is first-party evidence | Paid message next to customer reaction |
| A retailer or membership warehouse | Yes — current promotions and seasonal push | Live offers are the story |
| A direct-to-consumer startup | Yes — positioning shows up in ad copy first | Often the earliest signal of a repositioning |
| A person, an executive, a creator | No — people do not run Ad Library campaigns | Their company might; use the company as the topic |
| An AI tool, a framework, a developer product | No — resolution returns unrelated advertisers | A live check on one such topic returned 1,467 wrong-entity ads |
| A news, politics, or culture topic | No — nothing to resolve | The lane ends unresolved and spends a credit finding that out |

**Three mechanics that matter:**

1. **Resolution can pick the wrong company, and the footer tells you when it did.** The lane resolves the advertiser page by name from an ad search; the 📣 footer line names the page it resolved and says `matched by partial name` when it fell back to the weakest match, so check it. If it is not the brand you meant, re-run with `--meta-ads-page`: `WebSearch("{TOPIC} facebook ad library")`, open the Ad Library result, and take the digits from its `view_all_page_id=` parameter. A `facebook.com/<name>` vanity URL is not a page id; the flag rejects it.
2. **A brand that advertises under product-line names still resolves.** Matching works in both directions, so an umbrella topic finds a product-named page and vice versa. What does not resolve is a brand whose pages share no word with the topic; that is the override's main use.
3. **The window means launched, not running.** Items are creatives that *started* inside the last 30 days. Long-running creatives from before are counted on the footer but never ranked, because "still advertising" is not news and "just launched this" is.

**Cost and latency, so you can set expectations:** one or two credits to resolve the advertiser (a second only when the first search finds no name match), up to two more for its creatives, and up to three for video transcripts — at most seven per default-depth run against a 10,000-call free tier. Transcripts add roughly 15 to 45 seconds. Quick depth pulls no transcripts at all, though it still spends the resolve and one page.

Store: `META_ADS_PAGE = {page id or empty}` — add `meta_ads` to `--search`, and pass `--meta-ads-page="{META_ADS_PAGE}"` only when you have a page id.

**Skip this step if:** no ScrapeCreators key is set, the topic has no brand whose advertising is evidence, or the user set `EXCLUDE_SOURCES=meta_ads`.

---

## Step 0.55 targeting details

**2b. Host Reddit threads.** Keep up to 50 `reddit.com/r/<sub>/comments/<id>/` URLs (skip share/redirect links). The engine reads the URLs, rehydrates the threads and checks their dates and relevance. For single-topic runs, pass them in the `reddit_threads` field at Step 1 with `--reddit-threads -`.

**2c. Host TikTok/Instagram URLs.** If TikTok or Instagram is active and `has_scrapecreators` is false, run 2–3 searches (`{TOPIC} site:tiktok.com`, `{TOPIC} tiktok account`, `site:instagram.com reel {TOPIC}`). Keep up to 40 post and creator URLs, including older results. Add up to 5 relevant handles to `RESOLVED_TIKTOK_CREATORS`. For single-topic runs, pass the URLs in `shortform_urls` at Step 1 with `--shortform-urls -`.

**3. TikTok hashtags + creators** - **INFER these from topic knowledge. Never WebSearch for a TikTok account (2c aside); most people and CEOs have none.**

- **Hashtags:** Infer 2-3 from the topic name + category. Examples: "Kanye West" → `kanyewest,ye,bully`. "Claude Code" → `claudecode,aiagent,aicoding`.
- **Creators:** Only for a creator, influencer, or brand likely on TikTok; skip CEOs, politicians, other people.

Store as `RESOLVED_HASHTAGS` and `RESOLVED_TIKTOK_CREATORS`.

**4. Instagram creators** - Use named accounts; otherwise infer known celebrity, brand, or creator handles. Skip tech CEOs and abstract concepts. Never WebSearch for a handle.

Store as `RESOLVED_IG_CREATORS`.

**5. YouTube content queries** - Infer 2-3 YouTube content-type queries from the topic without searching.

- **For music artists:** `'{TOPIC} album review'`, `'{TOPIC} reaction'`
- **For products/SaaS:** `'{TOPIC} review'`, `'{TOPIC} tutorial'`
- **For comparisons:** `'{TOPIC_A} vs {TOPIC_B}'`
- **For people in the news:** `'{TOPIC} interview {YEAR}'`, `'{TOPIC} latest news'`

Store as `RESOLVED_YT_QUERIES`.

**6. First-party positioning** - **MANDATORY when WebSearch is available, for company / product / service topics.** If the topic (or, in a vs-run, an entity) is a company, product, or service with a public presence, fetch its CURRENT stated positioning, never from memory: positioning goes stale, and a stale claim produces a false gap. Use first-party sources: the homepage tagline, docs, pricing, or a "compare/why-us" page. Fold this into the per-entity passes above where you can (add `official site` to a query); otherwise run one focused search per entity (`{TOPIC} official site`, `{TOPIC} pricing`). Store the one-line value prop and any explicit claims ("zero-config", "fastest", "open source") as `RESOLVED_POSITIONING`. Use it to ground `What it is` descriptions in today's pitch, to reject off-brand name matches, and for the synthesis pitch-vs-pulse beat. Skip it (and omit `RESOLVED_POSITIONING`) for people, events, abstract concepts, and ownerless topics: the test is an identifiable first party with a fetchable pitch. People NEVER pass, not even founders or creators whose companies would: MrBeast the company qualifies, Jimmy Donaldson the person does not, and a person-vs-person run gets no positioning research. Bitcoin has no authoritative first party; a foundation or fan site does not count.

**Concrete examples:**

| Topic | WebSearches needed | Reddit subs | TikTok hashtags | TikTok creators | IG creators | YT queries |
|---|---|---|---|---|---|---|
| **Kanye West** | 2 (subreddit + BULLY news) | `Kanye,WestSubEver,hiphopheads,Music` | `kanyewest,ye,bully` | (inferred: `kanyewest`) | (inferred: `kanyewest`) | `kanye west bully review,kanye west bully reaction` |
| **Sam Altman vs Dario** | 2 (subreddit + AI CEO news) | `artificial,MachineLearning,OpenAI,ClaudeAI` | `samaltman,openai,anthropic` | (skip - CEOs don't TikTok) | (skip - CEOs don't Reel) | `sam altman interview 2026,dario amodei interview 2026` |
| **Tella** (SaaS) | 2 (subreddit + Tella news) | `SaaS,Entrepreneur,screenrecording,productivity` | `tella,tellaapp,screenrecording` | (search: `tella screen recorder TikTok`) | (inferred: `tella.tv`) | `tella screen recorder review,tella tutorial` |

**For comparison queries ("X vs Y" or "X vs Y vs Z") - MANDATORY per-entity resolution:**

For each entity in the comparison, resolve each lookup type below. Batch them into 3-4 WebSearch calls by combining entities per query - do NOT fire one search per entity per type.

Per-entity lookup types to resolve:

1. **Project X handle** - the project's official or primary X/Twitter account
2. **Project GitHub repo** - `owner/repo` format (e.g., `openai/openai-python`)
3. **Founder/maintainer X handle** - the person or team behind the project
4. **Relevant subreddits** - project-specific subreddits (e.g., `r/openclaw`) AND general-category subreddits (e.g., `r/LocalLLaMA`)
5. **Trustpilot domain** (company/brand/service, and only when `trustpilot_can_run`) - the entity's Trustpilot review-page domain per Step 0.5d; peers carry it as `trustpilot_domain` in their `--competitors-plan` entry, the main topic via the outer `--trustpilot-domain` flag (either pin auto-activates Trustpilot for the run)

Example batching for "OpenClaw vs Hermes vs Paperclip":

```
WebSearch("OpenClaw Hermes Paperclip github repos AI coding agent")
WebSearch("OpenClaw Hermes Paperclip founders twitter X handles")
WebSearch("OpenClaw Hermes Paperclip reddit subreddits community")
```

After resolving, display every lookup type per entity in the Resolved block before running the engine:

```
Resolved (comparison):
- OpenClaw: X @openclawai | GitHub openclaw/openclaw | Founder @steipete | Reddit r/openclaw, r/AI_Agents
- Hermes: X @hermesagent | GitHub nousresearch/hermes | Founder @NousResearch | Reddit r/hermesagent, r/LocalLLaMA
- Paperclip: X @paperclipai | GitHub dotta/paperclip | Founder @dotta | Reddit r/OpenClawInstall
```

The visible Resolved block (per-entity, all types each) is the observable check that Step 0.55 happened for this comparison. One that lists only 3 project handles, with no founders or GitHub repos, is a Step 0.55 regression. This must stay canonical.

