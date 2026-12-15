# Target audience and product concepts: research report

- Status: DRAFT v1 (before skeptic review)
- Stage: 0. Frame. Feeds Stage 1, Plan (intent/v1/intent.md)
- Date: 2026-12-13
- Method: five specialist agents working from one shared briefing (personas, Maine travel agent, industry analyst, content strategist, monetization consultant), synthesis, an independent skeptic review, and a final review. The agent analyses are in research/swarm/ and are the evidence base; this report cites them as [A1] to [A5].
- Labels: **Fact** (sourced in the agent files), **Estimate** (inputs shown), **Assumption** (needs a test).

## 1. Executive summary

1. **Target by trip stakes, not by age or season.** The core audience is the **high-stakes coastal planner**: out-of-state visitors on their first to third Maine trip, planning 3+ nights across more than one stop, June to mid-October, mostly ages 35 to 64, couples and families. Fly-in visitors are the premium subset. Pool: about 1.0M travel parties a year (Estimate) [A1].
2. **Rick's challenge was half right.** Older adults are a weak target for an "AI app" (right), and a season-specific product is weaker (right). But fall trips are not short weekend getaways: in 2025 they averaged 4.8 nights versus 4.9 in summer, and fall had more first-timers and fly-ins than summer (Fact, MOT) [A1, A2]. H1 holds for winter and spring only.
3. **Itinerary generation is free now, including on Maine's own site.** VisitMaine.com and Visit Portland both run Mindtrip (Fact) [A3]. What people will pay for is **judgment**: "is this realistic?", where to sleep, what to skip, what to do instead, and what to do when the plan breaks. General AI gets these wrong for Maine: the Bangor Daily News caught ChatGPT, Claude and Gemini misstating Acadia's reservation, trail and shuttle facts (Fact) [A3].
4. **Every strong concept shares one foundation:** a verified, dated Maine content graph, agentic AI as a grounded curator and ranker (never the front door), an itinerary critique engine, and Rick's labeled local voice. The concepts differ in hero job, form factor and revenue engine.
5. **Pricing: one-time, per trip.** Maine buyers already pay $16 to $59 per trip for audio tours and itinerary packs; travel subscriptions have the weakest economics of any app category (Fact) [A3, A5].
6. **Traffic, not market size, is the binding constraint.** $10K a month needs about 21,000 visitors a month at base-case conversion (Estimate) [A5].
7. **The timeline is the hard part.** In the base model the first $10K month arrives in month 16 (April 2028) and a $10K 12-month average around month 21. Only the optimistic case meets the 12-month window (Estimate) [A5]. The 2027 planning season (February to May) is the one launch window that matters.
8. **Recommendation:** build Concept 1 ("Plan Check") as the product, use Concept 2's free content as the acquisition engine, and add Concept 3's Southern Maine and Route 1 audio drive as the second revenue line. Of the alternatives, the multi-generational planning service (Alt B) is the most promising complement.

## 2. What the research found

### 2.1 Rick's hypotheses, tested

| # | Hypothesis | Verdict | Key evidence |
|---|---|---|---|
| H1 | Shoulder-season trips are shorter, single-location weekends | **Contradicted for Sep to Oct; supported for winter and spring** | Fall 2025: 4.8 nights (summer 4.9), 43% single-region (summer 46%), fly-in 28% (summer 17%). Winter: 4.2 nights, 58% single-region (2022). [A1, A2] |
| H2 | Summer trips are longer, more planned, the bigger opportunity | **Partly supported** | Summer has 2.9x the visitors and the longest planning (about 60 days). But summer is heavier in repeat visitors, residents and day trips. Summer is the bigger pool; fall has a higher density of high-stakes planners. About 71% of modeled revenue falls June to October. [A1, A5] |
| H3 | A one-season product is weaker than year-round | **Supported, with a twist** | Use is episodic in every season. Value comes from serving summer, fall and spring trips with one engine and from selling during planning (Feb to May), not from daily use. Cloning to other New England regions adds volume but not a smoother calendar. [A1, A3, A5] |
| H4 | Older adults are a weak target for a paid AI app | **True for 70+, false for 50 to 64** | Smartphone ownership 90% at 50 to 64, 78% at 65+. AI chatbot use 42% at 50 to 64, 23% at 65+. AI for travel planning among 50+ doubled to 16% in a year. Older travelers are the core buyers of paid curated travel content (82% of Fodor's audience is 55+). They reject "AI app" positioning, not payment. [A1, A3] |
| H5 | Broad audience, built for a core | **Supported** | Segments overlap. The high-pain constraints (kids' ages, dogs, mobility, rain) cut across ages, so they work as filters on one core. [A1, A4] |

### 2.2 How Maine trips are planned, and where they break [A2]

- **Three trip types, three needs.** Major vacations (5+ nights) need base, nights and drive-time help. Getaways (2 to 3 nights) want one confident pick and "what's open," and pay almost nothing. Interest trips (Acadia, lighthouses, foliage, dogs) buy exact mechanics.
- **Seven predictable failures**, all encodable as rules without site visits: the Route 1 time trap (Wiscasset); Bar Harbor in peak weeks and on cruise days; minimum stays breaking one-night-per-town plans; Cadillac reservations (30% at 90 days, 70% at 2 days, 10 a.m. ET); fog and rain on ledge hikes; off-season closures; Ogunquit parking.
- **The smarter alternative is usually a base or timing swap, not a secret place:** Southwest Harbor or Trenton instead of Bar Harbor, Rockland instead of Boothbay, Portsmouth instead of a Boston gateway night, Salem on a September weekday.
- **People expect facts free and pay for judgment.** A human advisor charges about $350 for a week of planning; willingness to pay for a digital equivalent is estimated at $19 to $49 per major trip (low confidence).
- **Rick's edge is real but narrow:** strongest on Mount Desert Island town rhythms, then Wells and Ogunquit beach logistics. Elsewhere it must come from sourced rules and community consensus.

### 2.3 The market [A3]

- **Commoditized (never charge):** itinerary generation, maps, routing, POI lists, reviews, collaboration, offline storage, general "near me" answers.
- **Scarce and defensible for a solo Maine product:** a verified, dated operational fact layer; opinionated ranking with alternatives (a DMO must treat members equally and cannot say "skip Bar Harbor in August"); feasibility judgment; Plan B replanning; Southern Maine and MidCoast depth; a named local voice.
- **Incumbents are consolidating around booking:** Expedia bought Layla, OpenAI acqui-hired and closed Odessia, Mindtrip absorbed Thatch. Google's Ask Maps (March 2026) moves into "near me" questions. Local depth is left to specialists.
- **Paid Maine content exists:** Acadia GPS audio tours at $15.99 to $19.99; a creator's Acadia itinerary pack at $59; Moon Coastal Maine at $21.99. No strong audio tour covers the Southern Maine beaches or the Route 1 MidCoast.
- **Assistant apps** (MCP apps in Claude and ChatGPT) are cheap reach and credibility, not revenue: discovery is unreliable and in-chat checkout was walked back.

### 2.4 Content [A4]

- **One verified content graph, not articles:** typed units (fact atoms, place cards, swap cards, base verdicts, Plan B cards, rules calendars, route legs, templates), each with sources, last-verified date, season window, constraints, confidence and origin (official, community consensus, Rick's memory, Rick-verified).
- **Pipeline:** an approved source registry of about 300 public URLs, scheduled ingest, agentic AI extraction and drafting, confidence scoring, change detection, and Rick's review queue. No scraping of Facebook, Reddit, Google Places or review sites.
- **Give away the units, sell the assembly.** Free swaps, verdicts and sample critiques earn traffic and citations by AI assistants; the paid product assembles them for the traveler's own dates and constraints.
- **Load (Estimate):** about 540 units and 1,270 fact atoms at launch; about 190 hours of Rick's content time over 5 months (10 to 14 hours a week during build), then about 40 hours a year of fact upkeep.
- **Precedent:** Dirt In My Shoes (an ex-ranger, tiny team) sells $29 to $59 park itinerary packs to 16,000+ customers with a 50,000+ email list (Fact).

### 2.5 Money [A5]

- **Recommended mix:** a one-time Trip Pass on web checkout ($24, test $19 to $39) as the engine; a capped $99 "Rick Review" (agentic AI drafts, Rick edits and signs); lodging-first affiliate links at the base-choice step; a Southern Maine and Route 1 GPS audio drive sold in-app and through Viator; small Etsy and host-QR lines.
- **Rejected for 18 months:** subscriptions, paid placement in rankings, data licensing, sponsorship sales.
- **Web checkout first:** about 4% fees versus 15% in-app; Apple currently takes no commission on US link-outs (Fact).
- **Three scenarios** (month 1 = January 2027; net revenue):

| Scenario | Conversion | Visitors at M12 (deseasonalized) | First $10K month | 12-month average reaches $10K |
|---|---|---|---|---|
| Conservative | 0.8% | 6K | Never in 18 months (peak about $5K) | Never in 18 months |
| Base | 1.5% | 12K | Month 16 (Apr 2028) | About month 21 (Sep 2028) |
| Optimistic | 2.2% | 15K | Month 6 (Jun 2027) | Month 15 (Mar 2028) |

- **Year-one base revenue:** about $47K net, with November to March running below costs.
- **Rick's time for traffic:** 15 to 20 hours a week in season (community answers, answer pages, newsletter, marketplaces).

## 3. Recommended target audience

**Core (built for): the high-stakes coastal planner.**
- Out-of-state, first to third Maine trip, 3+ nights, multi-stop, June to mid-October.
- Ages roughly 35 to 64; couples and families.
- Premium subset: fly-in visitors (17% of summer, 28% of fall), with the most route complexity and money at stake.
- Their trigger moments: flights or lodging booked (about 2 months out), posting "is this realistic?" in a Facebook group, the Cadillac release window, a bad forecast the night before.

**Persona sketches [A1]:**
- **"The first big Maine trip":** a fly-in couple in their 40s, 7 nights in late September, wish list Ogunquit, Portland, Boothbay, Bar Harbor. Needs a realistic route, 2 or 3 bases, what to skip, Cadillac and parking right. Would pay $25 to $39 once.
- **"The family coastal week":** parents around 40, kids 7 and 11, driving from Philadelphia, base near Wells, one push to Acadia. Needs age-fit picks, rain plans, the 9 a.m. parking wall. Would pay $19 to $29; likely to use AI chat.
- **"The second look":** a couple around 60 on their second trip, 8 nights in early October, wants "the Maine we missed." Needs credible alternatives (Schoodic, Stonington, Lubec, Midcoast islands), small towns, 2 to 4 mile walks. Would pay $29 to $39 once; prefers cards and maps to chat.

**Broader (served, not built for):** active couples 55 to 69; families of every age band (exact ages as inputs); solo travelers; dog owners and mobility-limited travelers (filters with sourced data); photography, food and brewery travelers (interest layers); Maine residents and Maine-connection travelers (free tier).

**Ignore for now:** cruise passengers, RV-specific planning, Canada-specific features, loyal 11+ visit repeaters as payers, one-night weekenders as payers.

**Design for the median visitor (about 52), not a 30-year-old chat native or a 75-year-old app avoider.** Lead with cards, maps, verdicts and sources; offer chat as a helper.

## 4. The shared foundation (every concept below uses it)

1. **Verified Maine content graph** with dates, sources, confidence and origin on every unit.
2. **Agentic AI as grounded curator and ranker:** it explains only from vetted units; a grounding pass labels anything else as opinion. Never "AI" in the headline.
3. **Itinerary critique engine:** checks a trip against drive times, minimum stays, opening dates and reservation windows, and proposes swaps.
4. **Rick's labeled voice:** "Rick's call" on verdicts, concentrated where he lived (Mount Desert Island, Wells and Ogunquit).
5. **Web first:** mobile web or PWA with web checkout; app store wrapper later; email list from day one.
6. **Whole-coast routes with deep coverage first in Southern Maine and MDI**, thin coverage elsewhere, then deepen.

## 5. Concepts

Working titles only.

### Concept 1: "Plan Check" (critique-first trip planner) **[Recommended core]**

- **One line:** paste or build your Maine trip and get an honest, local verdict: what's realistic, where to sleep, what to cut, what to do instead, and a Plan B for every day.
- **Audience:** the core, all three personas.
- **Hero job:** "Is this realistic?" (the largest question cluster) and base choice.
- **Form:** mobile web and PWA first; offline Here mode for the trip; app wrapper by year two; MCP app as a discovery channel.
- **Free:** a quick realism score with the top 3 problems as a shareable card; base comparisons; swap cards; the Cadillac and cruise calendar with reminders.
- **Paid:**
  - Trip Pass $24: full critique and re-sequencing, a base-and-nights optimizer, a booking calendar with alerts, Plan B packs, offline Here mode, a printable trip book, sharing with up to 6 travelers.
  - Rick Review $99, capped at 40 a month.
  - A group or reunion pass at $39 and a gift pass.
- **Revenue engine:** Trip Pass, with lodging affiliate at base choice.
- **Path to $10K:** the A5 base model: first $10K month in month 16, a $10K average around month 21; optimistic hits the 12-month window.
- **Rick's load:** the content graph plus traffic work, about 20 to 30 hours a week in season (Estimate, combining A4 and A5).
- **Biggest risk:** conversion below 1%, or Facebook groups banning links.
- **Fit:** strongest fit with Rick's stated problem and Plan mode and Here mode.

### Concept 2: "Coast Guide" (opinionated local guide, content-led)

- **One line:** an independent, opinionated guide to the Maine coast in the spirit of a classic guidebook writer, delivered as a website, newsletter and app, with "standard versus smarter" briefs for each region.
- **Audience:** the core plus returning visitors and readers who love Maine (the Down East reader profile).
- **Hero job:** "Where should we go instead?" and "Is it worth it?"
- **Form:** website and newsletter first; app as the paid companion.
- **Free:** regional briefs, swap cards, answer pages, the weekly change log.
- **Paid:** downloadable regional trip packs ($19 to $39), an annual "Rick's Maine" edition, the app companion.
- **Revenue engine:** packs and display ads on free pages; affiliate.
- **Path to $10K (Estimate):** about 330 packs a month at $30 net. The Dirt In My Shoes precedent shows the model works, but it took a large email list. Realistically 18 to 30 months.
- **Rick's load:** highest writing load of the concepts; search traffic is shrinking under AI summaries [A4].
- **Biggest risk:** traffic. Content-led sites lost 40% to 70% of traffic to AI summaries.
- **Fit:** closest to Rick's Rick Steves inspiration and personal passion; weakest on software leverage.

### Concept 3: "Route Companion" (in-trip, location-aware drive guide)

- **One line:** a GPS-triggered audio and card guide for the drive, starting with the Southern Maine coast and Route 1 MidCoast (where no product exists), then Mount Desert Island, with live Plan B alerts.
- **Audience:** drivers on the trip (78% of visitors drive), including older travelers who would never download an "AI planner."
- **Hero job:** "Tell me what's worth stopping for, right here, and what to do if the plan breaks."
- **Form:** app (offline audio needs it), sold also as a listing on Viator, AAA and Expedia.
- **Paid:** $14.99 to $19.99 per route, bundles.
- **Revenue engine:** per-route sales, with marketplaces supplying buyers.
- **Path to $10K (Estimate):** about 900 units a month on average at about $11 net, or about 2,000 a month at peak. The base model shows only about 120 units at peak for one route. **Not a standalone path to $10K within 12 months**; a strong second revenue line.
- **Rick's load:** 6 to 8 weeks per route to script and record in his own voice; then low.
- **Biggest risk:** GuideAlong or Shaka Guide adding Southern Maine routes.
- **Fit:** strong use of Rick's voice; demand that Rick does not have to generate.

### Concept 4: "Inn Concierge" (embedded, B2B2C, self-serve)

- **One line:** a free QR-code microsite and SMS "what now?" concierge that inns and rental hosts give their guests: today's picks, Plan B for the weather, parking, what's open, with the Trip Pass and affiliate links behind it.
- **Audience:** guests at the inn (all ages; no download), and hosts who want fewer questions.
- **Hero job:** in-trip "what should we do today?" at the property.
- **Form:** QR microsite, SMS, embeddable widget; self-serve host signup.
- **Paid:** hosts $12 a month for a branded version; guests upgrade to the Trip Pass.
- **Revenue engine:** host subscriptions plus guest conversions.
- **Path to $10K (Estimate):** about 830 paying hosts at $12, out of about 21,500 Maine short-term rental listings. The A5 base model reaches only 60 paying hosts by month 18 without sales effort.
- **Rick's load:** low content load; host support and onboarding.
- **Biggest risk:** adoption without a salesperson; host-guidebook tools are free (Hostfully).
- **Fit:** uses Rick's B2B2C experience; best treated as a distribution channel, not the business.

### Concept scoring

Scale 1 to 5 (5 best). Weighted for Rick's goals and constraints.

| Criterion (weight) | C1 Plan Check | C2 Coast Guide | C3 Route Companion | C4 Inn Concierge |
|---|---|---|---|---|
| Solves Rick's stated problem (1.5) | 5 | 4 | 3 | 3 |
| Audience size reached (1.0) | 4 | 4 | 3 | 3 |
| Willingness to pay (1.25) | 4 | 3 | 4 | 2 |
| Solo feasibility: build plus content (1.25) | 3 | 2 | 4 | 3 |
| Reach without sales (1.25) | 3 | 3 | 4 | 2 |
| Time to $10K (1.5) | 3 | 2 | 2 | 1 |
| Defensibility vs free tools (1.0) | 4 | 3 | 4 | 2 |
| Passion and style fit (0.75) | 4 | 5 | 4 | 2 |
| **Weighted total (max 47.5)** | **35.5** | **29.8** | **32.5** | **21.3** |

## 6. Alternative concepts (different from the framing so far)

### Alt A: "Acadia Copilot" (a narrow logistics utility as the wedge)

- **Idea:** forget the whole trip. Own the most painful 48 hours: Cadillac release alerts (90-day and 2-day), parking fill predictions, the shuttle, cruise-day calendar, fog and Plan B, and a "missed it, now what" rescue.
- **Why different:** a utility, not a guide; SMS and alert-led; drives the funnel for the full planner.
- **Size:** about 4M Acadia visits a year (Fact); the single biggest question cluster in the social research.
- **Money:** free calendar; $9.99 season alert pass; upsell to the Trip Pass. $10K a month needs about 1,000 passes a month on average.
- **Risks:** NPS and Recreation.gov own the facts and could improve their tools; Recreation.gov terms must allow alert services (Assumption; verify); highly seasonal.
- **Verdict:** a strong free wedge inside Concept 1 rather than a separate business.

### Alt B: "Big Family Maine" (multi-generational and reunion trips, productized planning)

- **Idea:** the planning service for the hardest Maine trip: three generations or 9+ people. A house near the right base, accessibility for grandparents, kid-age plans, group meals, one shared plan everyone can see.
- **Why different:** service-first and higher price; the buyer is often an adult child planning for parents (30% of travelers 70+ say younger relatives plan more of their trips; 22% of travelers 50+ took a multigenerational trip in two years) [A1].
- **Money:** $149 to $299 per trip (agentic AI drafts, Rick reviews), plus high-value vacation rental affiliate commissions. $10K a month at about 50 trips a month.
- **Risks:** capacity-bound by Rick's review time; summer-heavy; group decision cycles are slow.
- **Verdict:** a promising complement to Concept 1 that raises revenue per customer and fits Rick's judgment; worth a fake-door test.

### Alt C: "Coast with the Dog" (a structured niche that clones across New England)

- **Idea:** the definitive coastal New England guide for traveling with a dog: beach dog seasons and hours by town, trail rules, dog-friendly lodging, patios, Plan B, starting in Maine and cloning to the NH Seacoast, North Shore and Cape.
- **Why different:** a niche defined by a constraint, not a place; built for the template-and-clone strategy; dog owners travel in shoulder seasons when beach bans lift.
- **Money:** a per-trip pass plus pet-friendly lodging affiliate; a natural sponsor category later.
- **Risks:** market size in Maine is unverified (weak national data [A1]); rules vary town by town and change seasonally, which is a lot of atoms to maintain.
- **Verdict:** a good second product to prove the clone template, after the core works.

## 7. Recommendation

1. **Build Concept 1 as the product**, on the shared foundation, with Alt A's Acadia calendar and alerts as the free wedge.
2. **Use Concept 2's free units as the acquisition engine** (answer pages, swaps, briefs, newsletter, a published AI accuracy benchmark), not as a separate business.
3. **Add Concept 3's audio drive** for Southern Maine and Route 1 as the second revenue line once the pass converts.
4. **Run Alt B as a fake-door test** inside Concept 1 (a "group trip" option at $149).
5. **Treat Concept 4 and the MCP app as distribution channels.**

## 8. Inputs for the Plan stage

- **Problem (Rick's words):** "Travelers to Maine struggle to figure out where to go on their Maine vacation."
- **Outcome:** a realistic, opinionated trip plan with alternatives to the canon and a Plan B, trusted because every fact is dated and sourced.
- **Success measures (product works for the user):** critique accuracy on the top-100 benchmark; share of critiques that change a traveler's plan; pass conversion; refund rate; in-trip Plan B use.
- **Tests before building much** [A5]: price fake door ($19, $29, $39); paid Rick Review; share loop; affiliate click-out; audio demand; host self-serve; paid CAC.
- **Decisions for Rick:** confirm the core audience; confirm Concept 1 plus supporting lines; accept the timeline reality, or change the target to a $10K peak month in 2027.

## 9. Sources

The evidence and source URLs are in the five agent files: research/swarm/agent1-personas.md, agent2-travel-agent.md, agent3-industry.md, agent4-content.md and agent5-monetization.md.
