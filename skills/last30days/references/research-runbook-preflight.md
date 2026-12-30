# Research runbook detail: Step 0.45 keyword traps

Read this file from `research-runbook.md` whenever Step 0.45 matches a keyword-trap class, before reframing or asking the clarifying question. The runbook keeps the five class triggers and the one-turn gate; this file keeps why each class fails, the exact handling, and example wording.

## The five classes

**Class 1: Demographic shopping query**
- Pattern: `gift for {age} year old {gender}`, `what to buy for my {relationship}`, `present for {demographic}`, `birthday gift for {age} {gender}`.
- Why it fails: Reddit posts use relationship + hobbies + budget, not "42 year old man" (that pulled unrelated r/todayilearned and r/japannews posts).
- Action: **Ask ONE clarifying question upfront**:
  > "Before I research, tell me a bit more - hobbies (cooks / runs / reads / gaming / outdoors / golf / music)? Relationship (husband / dad / friend / boss / brother)? Budget range? A 'gift for a 42 year old man' is a wide net; hobbies + relationship narrow it 10x."
- If the user declines to narrow ("just run it"), reframe to generic-demographic and scope to gift subreddits:
  - Drop the literal age (causes collisions like Jackie Robinson #42)
  - Rewrite as `gifts for men in their 40s` or `gifts for men who [hobby]`
  - For local engine research, scope `--subreddits=GiftIdeas,BuyItForLife,AskMen,malefashionadvice,Dads` (plus hobby-specific subs when known)
  - Note in the Resolved block: "Reframed demographic shopping query. Dropping literal age; scoping to gift communities."

**Class 2: Numeric / age keyword trap**
- Pattern: topic contains a specific number that collides with unrelated content (42 = Jackie Robinson + Hitchhiker's + a 42" quilt; 40 = 40th anniversary posts; 50 = state-count posts; 100 = bench-press posts).
- Why it fails: numbers dominate retrieval ("42" pulls jersey-number posts; "the 100" pulls TV-show posts).
- Action: Strip the number from the engine query unless integral to the topic ("GPT-4", "Area 51" keep; "40 year old man", "top 10 foods" drop). Keep it only in user-facing framing. Document in Resolved: "Dropping '{number}' from the search query - it is a keyword trap that pulls in unrelated content. Search will cover the concept generically."

**Class 3: Overly-literal concept phrase**
- Pattern: `how to use X`, `what is Y`, `tutorial for Z`, `explain A` — tutorial-shaped phrasing where social posts are in different vocabulary.
- Why it fails: social posts say "my Docker setup" or "Docker Compose tips", not "how to use Docker"; tutorial phrasing matches blogs, not discussions.
- Action: Reframe from tutorial phrasing to discussion phrasing: "how to use Docker" becomes "Docker tips tricks workflows" or "Docker production setups". Document the reframe in the Resolved block.

**Class 4: Generic single-noun common word**
- Pattern: topic is a single common noun with no specific hook (`bread`, `sneakers`, `coffee`, `shoes`, `headphones`).
- Why it fails: single-noun queries have no anchor — the corpus is infinite and the signal is noise.
- Action: Ask for specificity before running:
  > "{TOPIC} is a huge category - are you asking about {specific-facet-A}, {specific-facet-B}, or {specific-facet-C}? Each is a different community. Pick one or tell me the angle."

**Class 5: Non-English / non-Latin-script topic (Hebrew, Arabic, Chinese, Japanese, etc.)**
- Pattern: Any non-Latin character, including mixed-script queries.
- Risk: English-dominant Reddit, Hacker News, GitHub, and Polymarket may miss entity matches.
- Required steps:
  1. **Leave `--web-backend` unset unless requested.** This honors `LAST30DAYS_WEB_BACKEND`, then configured API priority (Brave, Exa, Serper, Parallel). With no key or pin, use the host's native web search if available; otherwise use the engine's keyless floor. Never force `--web-backend brave` for non-Latin text; explicit Brave needs `BRAVE_API_KEY`.
  2. Skip `--subreddits` unless a known English-speaking or bilingual community covers the topic. Avoid generic communities.
  3. In Resolved, state the language, web search in that language, and possible English-source coverage gaps. Name a backend only if the engine or host reports it available.
  4. Flag missing X/Twitter and YouTube as the highest-value sources for deeper coverage.

**When the user provides context inline:** if a Class 1 query already contains hobbies/relationship/budget ("gift for my cooking-obsessed husband, $200"), SKIP the clarifying question and go straight to the reframe + scope action.
