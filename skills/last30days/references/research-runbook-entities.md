# Research runbook detail: entity resolution

Read this file from `research-runbook.md` before Step 0.5 resolution whenever the topic is a person, company, product, project, or creator, or X/GitHub/ticker/company flags may apply. The runbook keeps the flag checklist and checkpoints; this file keeps how each entity flag is resolved, with examples.

## Section A: Resolve X Handles (only when X is active and the topic could have X accounts)

If `ACTIVE_SOURCES_LIST` contains `x` and TOPIC looks like it could have its own X/Twitter account - **people, creators, brands, products, tools, companies, communities** (e.g., "Dor Brothers", "Seedance"), do WebSearches to find handles in three categories. If X is not active, skip this section without prompting.

**Restrict X searches with the tool's domain filter, not `site:x.com` (often ignored).** Use the domain parameter (Claude Code WebSearch: `allowed_domains: ["x.com", "twitter.com"]`); without one, keep only x.com / twitter.com URLs. No x.com URLs means the search failed: rephrase and retry.

**The engine checks this step:** a hosted run whose plan searches `x` for an entity-shaped topic exits 2 without `--x-handle` or `--no-x-handle="{reason}"`. Use the latter only after both lookups below come up empty.

**1. Primary handle** (the entity itself):
- **Company, product, or service:** pass `--official-site={domain}`. Live runs read the site's X and GitHub links. For a past cutoff, pass the accounts used then.
- **Otherwise, or when the site links no X account:**
```
WebSearch("{TOPIC} on X", allowed_domains: ["x.com", "twitter.com"])
```

**2. Company/organization handle OR founder/creator handle** -- This mapping is bidirectional:
- If the topic is a **PERSON**, resolve their company's X handle. A CEO's story is inseparable from their company's story.
- If the topic is a **PRODUCT or COMPANY**, resolve the founder/creator's personal X handle. The creator's personal account often has the most candid, high-signal content.
```
WebSearch("{TOPIC} company CEO", allowed_domains: ["x.com", "twitter.com"])
```
OR for products:
```
WebSearch("{FOUNDER_NAME} {TOPIC} founder", allowed_domains: ["x.com", "twitter.com"])
```
Get the founder's name from news first. Handles often omit the name (TypeSafe's Diogo Almeida is @CompleteSkeptic), so take it from evidence: an `x.com/{handle}/status/...` result titled "{Name} on X", or a "{Name} (@handle)" mention.
Examples: Sam Altman -> @OpenAI, Dario Amodei -> @AnthropicAI, OpenClaw -> @steipete (Peter Steinberger), Paperclip -> @dotta, Claude Code -> @alexalbert__.

**3. 1-2 related handles** -- People/entities closely associated with the topic (spouse, collaborator, band member), PLUS 1-2 prominent commentator/media handles that regularly cover this topic:
```
WebSearch("{RELATED_PERSON_OR_ENTITY} on X", allowed_domains: ["x.com", "twitter.com"])
```
Commentators: music accounts (@PopBase) for an artist, tech media (@TechCrunch) for a CEO, category reviewers for a product.

Take handles from `x.com/{handle}` profile URLs, "{Name} (@handle)" mentions, and "Follow @handle" lines. Skip fan, parody, and news accounts: prefer a verified account, one the official site links, and consistent naming (@thedorbrothers, not @DorBrosFan).

Pass handles without @: `--x-handle={handle}` and `--x-related={h1},{h2},{company},{commentators}`. Examples: Kanye West is `--x-handle=kanyewest --x-related=travisscott,PopBase,HotFreestyle`; Sam Altman is `--x-handle=sama --x-related=OpenAI,TechCrunch`. Related handles get weight 0.3 so they do not crowd out the primary entity.

**Note about @grok:** @grok is xAI's AI on X. Cite it as "per Grok's AI analysis of [topic]", never as an independent human commentator.

**Skip this step if:**
- TOPIC is clearly a generic concept, not an entity (e.g., "best rap songs 2026", "how to use Docker", "AI ethics debate")
- TOPIC already contains @ (user provided the handle directly)
- Using `--quick` depth
- Neither the official site nor an X-restricted search found a first-party account (pass `--no-x-handle="{reason}"`)

Store: `RESOLVED_HANDLE = {handle or empty}`, `RESOLVED_RELATED = {comma-separated handles or empty}`

## Section B: Resolve the Stock Ticker

When the topic is a company, a person who leads one, or a product or subsidiary of a listed company, find the company's ticker in the pre-engine isolated web search dispatch and pass `--ticker="SYMBOL:Company"` (Waymo: `--ticker="GOOGL:Alphabet"`), folding the question into a planned search. Pass it only when sources agree the company is listed and trading: not a filed-but-unlisted ticker or one unconfirmed site. A person leading two gets both (`--ticker="TSLA:Tesla,SPCX:SpaceX"`). When unsure or not listed, pass nothing.

For a person who leads or founded a company, or a product of one, pass `--company="Name:site"`, the site being its homepage (Palmer Luckey: `--company="Anduril:anduril.com"`). It can confirm a `--linkedin-candidate`, so never take it from that profile. When a search shows its job-board URL on Greenhouse, Ashby, Lever, Workable, SmartRecruiters or Workday, pass `--jobs-board={URL}`; when unsure, pass nothing.

## Step 0.5b: Resolve GitHub Username (if topic is a person) — MANDATORY FOR PERSON TOPICS

**MANDATORY when the topic is a person (developer, creator, CEO, founder, engineer, researcher) and WebSearch is available.** Resolve GitHub independently of the X handle (a peer of Step 0.5). Without `--github-user={handle}`, GitHub search is a keyword match across all of GitHub (typically 5-10 thin unrelated items) instead of person mode scoped to `user:{handle}` (commits, PRs, releases, top-starred repos, READMEs).

```
WebSearch("{TOPIC} github profile", allowed_domains: ["github.com"])
```

Take the username from a `github.com/{username}` URL whose bio or pinned repos match the person (common names return several profiles), and pass `--github-user={username}` without @. Example: Peter Steinberger is `steipete`.

**Skip this step if:**
- TOPIC is clearly NOT a person (products, concepts, events)
- TOPIC already has `--github-user` specified by the user
- Using `--quick` depth
- WebSearch shows no GitHub profile for this person (report "no GitHub handle found for this person" and proceed without `--github-user` rather than fabricating one)

Store: `RESOLVED_GITHUB_USER = {username or empty}`

## Step 0.5c: Resolve GitHub Repos (if topic is a product/project)

If TOPIC looks like a product, tool, or open source project (not a person), resolve its GitHub repo for project-mode search:

```
WebSearch("{TOPIC} github repo", allowed_domains: ["github.com"])
```

Take `owner/repo` from `github.com/{owner}/{repo}` URLs and pass `--github-repo={owner/repo}`; for "X vs Y" pass both (`--github-repo=openclaw/openclaw,paperclipai/paperclip`). Project mode fetches live stars, READMEs, releases, and top issues.

**Skip this step if:**
- TOPIC is a person (use `--github-user` instead)
- TOPIC has no GitHub presence (not a software project)
- WebSearch shows no GitHub repo for this topic

Store: `RESOLVED_GITHUB_REPOS = {comma-separated owner/repo or empty}`
