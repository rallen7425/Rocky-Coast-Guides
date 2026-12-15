# Agent 4: Content strategy for a verified, opinionated Maine coast guide

Rocky Coast Travel Planner research swarm, Stage 0 (Frame). Prepared 2026-12-13. Builds on Agents 1 to 3.
Labels: **Fact** (with source), **Estimate** (inputs shown), **Assumption** (how to verify). Confidence: H, M, L.
Note: the required topics are written once, under the recommendation that owns them.

## 1. Bottom line

- **Rec 1 (foundation): build one verified content graph, not articles.** Typed units (fact atoms, place cards, swaps, base verdicts, Plan B cards, rules calendars, route legs) carry sources, last-verified date, season, constraints and confidence, and feed product, pages, newsletter and AI-assistant app. (H)
- **Rec 2 (acquisition): make itinerary critique the flagship format**, plus answer pages in askers' words and a yearly AI accuracy benchmark. It is the top question cluster and shows judgment free AI planners lack. (M-H)
- **Rec 3 (moat): treat Rick's voice as a captured, labeled asset**, concentrated in Southern Maine and Mount Desert Island (MDI). The pipeline drafts; Rick writes verdicts and records memory. Every claim is labeled official, community, or Rick. (M-H)
- **Search alone will not carry this** (AI summaries halve result clicks; independent guides lost 40% to 70% of traffic), **but AI assistants do cite specific, fresh travel pages.** Email and community presence are the hedge. (M-H)
- **Launch scope (Estimate): about 540 units and 1,270 fact atoms; about 190 hours of Rick's content time over 5 months (about 9 hours a week), then about 40 hours a year of fact upkeep.** (M)
- **Hard legal lines:** no scraping Facebook, Reddit, Google Places or review sites; no AI-written reviews; paraphrased facts only. (H)

## 2. Analysis

### 2.0 Evidence on content and reach, 2025 to 2026

| Finding | Label | Implication |
|---|---|---|
| Clicks on a result: 8% of visits with an AI summary vs 15% without ([Pew, July 2025](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/)) | Fact, H | Generic pages lose; capture readers by email |
| A travel blog lost about 40% of traffic in 2024 ([Dangerous Business](https://dangerous-business.com/?p=32498)); an expat local guide lost 70% after AI Overviews ([PPC Land](https://ppc.land/google-ai-overviews-cost-one-berlin-expat-guide-70-of-its-traffic/)) | Fact, H | Fact pages get absorbed first; facts must be fresher and dated |
| 22.6% of ChatGPT travel answers cite sources, highest of nine sectors; 54.1% of travel citations are reviews and UGC ([SEJ on Similarweb, July 2026](https://searchenginejournal.com/chatgpt-links-out-most-on-travel-questions/583824)) | Fact, M | Be cited directly and be present in the UGC that AI cites |
| AI-cited pages are 25.7% fresher than organic results ([Ahrefs, 17M citations](https://ahrefs.com/blog/do-ai-assistants-prefer-to-cite-fresh-content/)); AI favors deep, hyper-specific pages over homepages ([Similarweb, Apr 2026](https://aisearch.similarweb.com/blog/most-cited-domains-llms/); [SALT, Jan 2026](https://salt.agency/blog/travel-sector-ai-visibility-data-study/)) | Fact, M | One page per real question, with visible dates and real updates |
| Google: unique first-hand content, accuracy and freshness help in AI features; llms.txt, chunking and special schema do not ([Google, Dec 2026](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)); 97% of llms.txt files got zero requests ([Ahrefs](https://ahrefs.com/blog/llmstxt-study/)) | Fact, H | Spend effort on substance, not AEO gimmicks |
| Scaled content abuse policy covers mass low-value pages however made ([PPC Land](https://ppc.land/scaled-content-abuse/)) | Fact, H | No page factories; every public page needs a Rick verdict |
| Dirt In My Shoes (ex-ranger, tiny team): $29 to $59 park itineraries, 16,000+ customers, six-figure revenue, 50,000+ email list ([Thinkific](https://www.thinkific.com/blog/dirt-in-my-shoes-success-story/)) | Fact, M | Proven model: named expert, per-trip packs, email-first |
| BDN's May 2026 test of AI Acadia itineraries was syndicated by Bar Harbor Story and others ([Bar Harbor Story](https://barharborstory.com/2026/05/29/ai-is-giving-bad-advice-to-people-who-want-to-visit-acadia/)) | Fact, H | Maine media covers AI accuracy; a benchmark can earn press and links |

### 2.1 Rec 1 (rank 1): Build one verified content graph

**Why.** Every scarce asset from Wave 1 is a structured judgment about place, time and constraint. Prose goes stale and cannot feed a critique engine. With units, the agentic AI ranks and explains only from vetted material, so it cannot invent a ferry or misstate Cadillac rules (the failures BDN found).

**Content model.**

| Unit | Example | Extra attributes |
|---|---|---|
| Fact atom | "Cadillac Summit Road reservation May 20 to Oct 25, 2026, $6" | value, source span, volatility class, valid from/to |
| Place card | Verdict: Go / Go if / Skip / Instead | best time, time needed, crowd pattern, parking, open season |
| Swap card | "Instead of X, try Y" | trigger, who it suits and does not, time cost |
| Base verdict | Where to sleep and why | relative price band, peak and off-peak drive times to anchors, walkability, minimum-stay patterns |
| Plan B card | Trigger x base | trigger (rain, fog, bugs, full lot, failed reservation, cruise day, closure); kid-age, dog, mobility variants |
| Rules calendar | Release dates and seasonal rules | release time and zone |
| Route leg | Base to base | realistic time by season and day, stops, bypasses (Wiscasset) |
| Itinerary template | 3, 5, 7, 10 nights | arrival airport, bases and nights |
| Regional brief | "Standard vs smarter" | links to swaps and verdicts |
| Published critique | Consented before/after | each issue linked to its rule or swap |

**Common attributes:** region and town; season window; audience fit (party, min and max kid age); constraints (dog: allowed, leash, seasonal ban; mobility: surface, distance, grade, steps; stroller: yes, rugged wheels, no); linked atoms; sources (URL, tier, retrieved date); **last verified date and by whom**; **confidence**; **origin** (official, community consensus, Rick's memory, Rick-verified); affiliate flag.

**Confidence rubric.** High: tier-1 source (NPS, Recreation.gov, town, operator) checked within its volatility window, exact text match. Medium: tier-2 source (chamber, local news under 12 months) or Rick's memory confirmed by one public source. Low: community-only or Rick's memory alone; shown only as "Locals say" or "In Rick's experience," never for safety, reservation or price claims.

**How units combine.** A trip is bases plus route legs plus day plans. The critique engine checks it against atoms and rules (drive times, minimum stays, opening dates, reservation windows) and proposes swaps. The agentic AI ranks cards by the traveler's constraints and explains from card text only; a grounding pass maps each factual sentence to an atom or relabels it as opinion. Tides and weather come from NOAA and NWS at runtime, never stored.

**Sourcing and agentic AI pipeline (no writers, no site visits).**
1. **Source registry** Rick approves: about 300 public URLs (NPS, Recreation.gov, Island Explorer, town parking and beach pages, chambers, ferries, MaineDOT, local news).
2. **Ingest** on schedule, honoring robots.txt.
3. **Extract and draft:** an LLM extracts atoms with source spans and drafts card skeletons from sources plus Rick's transcribed notes.
4. **Confidence-score** by the rubric.
5. **Change detection:** classify diffs and map them to affected atoms and pages.
6. **Rick's review queue:** old and new value, source snippet, affected pages; approve, edit or reject. Later, auto-approve exact-match tier-1 date and price changes, logged publicly.
7. **Publish:** rebuild pages, set `dateModified`, write the weekly change log (newsletter copy), update API and MCP app.
8. **Monthly eval:** re-run the top-100 questions and score accuracy.

**Community consensus:** Rick reads groups as a member and logs patterns in his own words (claim, times seen, dates); Medium or Low until confirmed.

**Legal and ethical limits.**
- Facts are not copyrightable; expression is ([Feist](https://en.wikisource.org/wiki/Feist_Publications_v._Rural_Telephone_Service/Opinion_of_the_Court)). Paraphrase; never republish posts or name posters.
- Meta bars automated collection without written permission ([Meta](https://developers.facebook.com/docs/development/terms-and-policies/automated-data-collection/)); do not quote or link private group posts.
- Reddit requires a contract for commercial data use ([TechCrunch, May 2024](https://techcrunch.com/2024/05/09/reddit-locks-down-its-public-data-in-new-content-policy-says-use-now-requires-a-contract)) and sued Perplexity and SerpApi in October 2025 over scraping via Google results ([PBS](https://www.pbs.org/newshour/nation/reddit-sues-ai-company-over-alleged-industrial-scale-scraping-of-its-users-comments)).
- Google Places: only place IDs cacheable indefinitely, coordinates 30 days ([Maps Service Terms](https://cloud.google.com/maps-platform/terms/maps-service-terms)). Keep own coordinates; link out. Do not copy TripAdvisor or Yelp ratings (Assumption that their terms bar it; verify).
- NPS material is generally public domain; credit it; never use the Arrowhead ([NPS](https://www.nps.gov/aboutus/disclaimer.htm)).
- Fake and AI-generated reviews or testimonials are banned ([FTC, Aug 2024](https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials)). Disclose affiliates; never imply a visit that did not happen.
- Publish critiques only with permission, or as labeled composites.

**Freshness and trust.** Every card shows "Last verified [date] from [source]." Error policy: a public change log, a "Something wrong?" button and a 48-hour in-season fix-or-flag promise (compare [Rick Steves' public guidebook updates](https://www.ricksteves.com/europe/guidebook-updates)). Cadence: seasonal-critical facts (reservations, shuttle, beach and dog seasons, ferries) weekly February to June, else monthly; other facts monthly in season or yearly.

**Upkeep Estimate:** 1,270 atoms x 20% yearly change (Assumption; verify by tracking 200 atoms for 60 days) = 254 x 3 min = 12.7 h; 500 false flags x 0.5 min = 4 h; spring sweep 300 x 1.5 min = 7.5 h; closures 22 x 20 min = 7 h; 100 error reports x 5 min = 8 h. **About 40 h a year: under 1 h a week, 2 to 3 h a week March to June.** (M)

### 2.2 Rec 2 (rank 2): Lead with itinerary critique as content and acquisition engine

**Why.** "Is this realistic?" is the largest cluster, where Rick's judgment shows most, Mindtrip is weakest and people will pay (Agents 1, 2). Traffic binds, so the flagship format must also be the marketing. **Rule: give away the units, sell the assembly.** Swaps, verdicts, briefs, the rules calendar and sample critiques are free; the trip pass sells critique of *your* trip, Plan B for *your* dates, and Here mode.

**Distribution without a sales team.**
- **SEO and answer-engine optimization:** about 40 answer pages in askers' words ("Bar Harbor or Ellsworth?", "Missed Cadillac sunrise, now what?"). Verdict in the first two sentences, then dated, sourced facts; Person markup with Rick's real bio; submit to Google and Bing (Assumption that assistants draw on Bing; verify via citation logs). Skip llms.txt.
- **Facebook groups and Reddit:** Rick personally answers 4 to 6 itinerary posts a week, in full, in-thread, with no link unless allowed; discloses his tool when relevant; keeps Reddit promotion near 10% or less; asks admins about a monthly "free critique" thread. These answers become the UGC that AI cites. Never automated.
- **Newsletter:** "This week on the Maine coast": change log, reservation-release reminders, one swap, one critique. Biweekly January to March, weekly April to October, monthly off-season. Lead magnets: Cadillac release calendar, 7-night whole-coast route PDF. Resident newsletters like [Naptown Scoop](https://www.sidehustlenation.com/local-newsletter-business/) live on local ad sales (sales work), so treat email as conversion and retention.
- **Shareable critiques:** weekly before/after map with reasons, for site, newsletter, Pinterest and groups where allowed.
- **AI accuracy benchmark:** score Mindtrip on VisitMaine.com, ChatGPT, Gemini, Claude and Google AI Mode on the top-100 questions against verified atoms; publish method and all answers; pitch BDN, Bar Harbor Story, Press Herald and Down East in February; repeat each spring; brief vendors first.

**Coverage sequencing (December 2026 to June 2027).** Summer trips are planned about 60 days ahead and first Cadillac releases fall about 90 days before May 20, so the core must be live by February.

| Month | Build |
|---|---|
| 1 (Dec to Jan) | Registry and schema; Rick's recorded sessions (MDI, Wells, Ogunquit); rules calendar, 2026 values flagged "pending 2027"; benchmark runs |
| 2 (Jan to Feb) | Southern Maine and MDI deep tier; whole-coast legs and 7-night templates; 20 answer pages; benchmark out |
| 3 (Mar) | Critique intake; community answering; newsletter; Portland and MidCoast standard tier |
| 4 (Apr) | 20 more answer pages; DownEast and Portsmouth thin tier; weekly critiques |
| 5 to 6 (May to Jun) | Plan B variants by age, dog, mobility; Here-mode cards; weekly change log |

**Launch Estimate** (deep: Southern Maine, MDI; standard: Portland, MidCoast; thin: DownEast, Portsmouth gateway):

| Units | Count | Rick min each | Rick hours |
|---|---|---|---|
| Place cards (80 per deep, 40 per standard, 30 thin) | 270 | 15 deep, 8 other | 55 |
| Base verdicts and guides | 20 | 45 | 15 |
| Swap cards | 40 | 20 | 13 |
| Plan B cards | 48 | 15 | 12 |
| Rules and calendar units | 60 | 10 | 10 |
| Route legs | 20 | 15 | 5 |
| Itinerary templates | 12 | 45 | 9 |
| Regional briefs | 6 | 90 | 9 |
| Published critiques | 20 | 45 | 15 |
| Answer pages | 40 | 40 | 27 |
| Knowledge capture (6 sessions plus review) | | | 18 |
| **Total** | **about 536 units, about 1,270 atoms** | | **about 188** |

**Rick's hours (Estimate):** 188 h over 21 weeks is about 9 h/week, plus about 4 h/week of answers and newsletter from month 3: **10 to 14 h/week during build**, about 8 in season after, 3 to 4 off-season. Excludes software build. (M)

### 2.3 Rec 3 (rank 3): Rick's voice as a captured, labeled asset

**Why.** Google rewards first-hand experience, DMOs cannot rank members, and generic AI has no name. Rick's edge is narrow but deep (Agent 2): concentrate the voice where it is real.

| Rick writes or records | Pipeline drafts, Rick approves |
|---|---|
| Every verdict and "Rick's call" line; base verdicts; swap reasons | Fact atoms, sources, rules calendars, card skeletons |
| Voice-memo memory sessions per town (beaches by tide, cruise-day habits, what stays open) | Transcripts turned into labeled "Rick's memory" notes for fact-checking |
| Final pass on critiques; all community posts; newsletter intros | Draft critiques against rules; answer page drafts; change log; structured data |

**Voice rules** (independent, practical guidebook spirit, no Rick Steves brand, slogans or phrasing): verdict, then reason, then alternative; specific times, each sourced or labeled; say "skip" when true; name who a pick is *not* for; first person only where Rick lived it; readable on a phone in a parking lot.

**SAMPLES ONLY. Every [verify] item must be fact-checked before use.**

> **SWAP: Missed the Cadillac sunrise reservation**
> Instead of refreshing Recreation.gov at 10:00 two days out, pick one:
> 1. **Walk or bike up.** No vehicle reservation is needed on foot, by bike or by taxi (NPS). North Ridge is a steady climb of about an hour for fit adults [verify]. Bring a headlamp.
> 2. **Do sunset instead.** Same summit, easier to book [verify against 2026 sellouts], no 4 a.m. alarm.
> 3. **Watch sunrise from sea level** on the Park Loop's ocean side [verify dawn access].
> *Rick's call:* first-timers who aren't hikers should take sunset by car. Don't build a trip around one alarm clock.
> Source: NPS vehicle reservations, checked [date]. Confidence: rules high, hiking time medium.

> **PLAN B: Fog or drizzle on MDI, morning**
> *Drop today:* Beehive and Precipice (rungs and ledges are slick wet [verify NPS guidance]); Cadillac summit (you'll be inside the cloud).
> *Better in fog:* the carriage roads. Gravel, no cars, no cliff edges; Eagle Lake loop is nearly flat [verify distance]; leashed dogs allowed [verify]; rugged strollers fine [verify].
> *Indoors:* Abbe Museum, Bar Harbor [verify hours]. Everyone else arrives by 11.
> *Rick's memory:* fog often sits on the ocean side while Somes Sound is clearer, and it often lifts by early afternoon. Look again at 1 p.m. before writing off the day. [Rick's memory; medium]

> **BASE VERDICT: Ogunquit, Wells or Kennebunkport, 3 nights, June to mid-October**
> *Short answer:* **Wells** for value and beaches, **Ogunquit** to park once and walk, **Kennebunkport** for a splurge and quiet evenings.
> - **Ogunquit:** Marginal Way from your door, dinner without the car. Parking is scarce and app-paid; the town says park once and walk or take the trolley (ogunquit.org).
> - **Wells:** lower rates [verify with rate sample], long sand beaches, Wells Reserve for quiet walks. You'll drive to dinner. The Amtrak Downeaster stops here [verify], handy for Boston fly-ins.
> - **Kennebunkport:** inns and Dock Square; two-night weekend minimums are common (inn FAQs).
> *Rick's call:* also doing Portland? Sleep in Wells and drive north [verify peak time]. Only 5 nights with Acadia as the goal? Make Southern Maine a lunch stop, not a base.

### 2.4 Risks and mitigations

| Risk | Rec | Mitigation |
|---|---|---|
| Wrong fact strands a traveler | 1 | Safety and reservation facts High confidence or hidden; timestamped live data; 48-hour fix |
| Upkeep exceeds estimate | 1 | Cap launch at about 540 units; measure change rate first; trim thin tier before deep |
| Legal exposure from community or review data | 1 | Manual reading, paraphrase, no Places database; review terms before any integration |
| Search traffic never arrives | 2 | Email-first; community; benchmark press; judge by signups, not pageviews |
| Benchmark reads as an attack on MOT or Mindtrip | 2 | Neutral method, all answers and own errors published, vendors briefed first |
| Rick's memory is dated | 3 | Labeled, Medium or Low until confirmed; show "last seen by Rick" year |
| Groups ban Rick as promotional; voice drifts generic; Rick's time runs short | 2, 3 | No links by default and never automate; Rick writes every verdict; deep tier first, thin tier route-level only |

## 3. Hypotheses

- **H3 supported (M):** season windows let one graph serve summer, fall and spring; reservation releases and 60-day lead times spread use from January to October.
- **H4 partly supported (M):** format matters more than age; a named voice, cards, PDFs and email suit 50 to 69 year olds; chat-first content would not.
- **H5 supported (M-H):** constraint attributes serve the broad audience while content targets the core.

## 4. Implications for concepts

**Must:** a sourced content graph as core asset, agentic AI as grounded ranker; "last verified" and origin on every unit; critique as hero; Southern Maine and MDI depth inside whole-coast routes; email from day one; an MCP app that cites back.
**Avoid:** "best of" articles, mass town pages, scraping, undated facts, implied site visits, promotional posting, Google-dependent revenue.

## 5. Open questions and how to resolve them

1. **Fact change rate:** track 200 Southern Maine and MDI atoms for 60 days. Well above 20% a year doubles upkeep.
2. **Group tolerance:** ask Travel Maine (156K) and Acadia hiking (129K) admins in January; if no, weight Reddit, SEO and the benchmark.
3. **Does Rick's voice convert?** A/B test cards with and without "Rick's call."
4. **Are we cited?** Monthly 30-prompt panel across ChatGPT, Gemini, Perplexity and Claude.

**Would change these conclusions:** Google or Mindtrip adding dated, verified park data; groups refusing any tool-builder presence; upkeep above about 3 hours a week.

## 6. Sources

- https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/
- https://dangerous-business.com/?p=32498
- https://ppc.land/google-ai-overviews-cost-one-berlin-expat-guide-70-of-its-traffic/
- https://searchenginejournal.com/chatgpt-links-out-most-on-travel-questions/583824
- https://ahrefs.com/blog/do-ai-assistants-prefer-to-cite-fresh-content/
- https://aisearch.similarweb.com/blog/most-cited-domains-llms/
- https://salt.agency/blog/travel-sector-ai-visibility-data-study/
- https://www.5wpr.com/new/ai-travel-recommendations-what-632-542-google-answers-cite/ (Google AI cites Tripadvisor 7.8%, Reddit 3.9% on "things to do"; creator and community platforms 29.5% on "hidden gems")
- https://searchenginejournal.com/big-brands-dominate-ai-search-but-leave-openings-for-smaller-sites/595397
- https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- https://ahrefs.com/blog/llmstxt-study/
- https://ppc.land/scaled-content-abuse/
- https://www.thinkific.com/blog/dirt-in-my-shoes-success-story/
- https://www.beehiiv.com/case-studies/catskill-crew
- https://www.sidehustlenation.com/local-newsletter-business/
- https://www.ricksteves.com/europe/guidebook-updates
- https://barharborstory.com/2026/05/29/ai-is-giving-bad-advice-to-people-who-want-to-visit-acadia/
- https://www.bangordailynews.com/2026/05/28/hancock/acadia-national-park-ai-itineraries-joam40zk0w/
- https://en.wikisource.org/wiki/Feist_Publications_v._Rural_Telephone_Service/Opinion_of_the_Court
- https://developers.facebook.com/docs/development/terms-and-policies/automated-data-collection/
- https://techcrunch.com/2024/05/09/reddit-locks-down-its-public-data-in-new-content-policy-says-use-now-requires-a-contract
- https://www.pbs.org/newshour/nation/reddit-sues-ai-company-over-alleged-industrial-scale-scraping-of-its-users-comments
- https://cloud.google.com/maps-platform/terms/maps-service-terms
- https://www.nps.gov/aboutus/disclaimer.htm
- https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials
- Via Agent 2: https://www.nps.gov/acad/planyourvisit/vehicle_reservations.htm ; https://www.ogunquit.org/?p=55107 ; https://www.larkhotels.com/maine/kennebunkport/kennebunkport-captains-collection/faq
- Wave 1: agent1-personas.md, agent2-travel-agent.md, agent3-industry.md; context/top-100-questions.md
