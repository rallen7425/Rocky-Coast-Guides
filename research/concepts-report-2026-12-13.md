# Target audience and product concepts: research report

- **Status:** v2.3. Draft v1 was revised after an independent skeptic review (section 10), then after Rick's feedback on the goal and positioning (v2.1) and on the concepts (v2.2, section 0). **Section 0 is the current direction.**
- **Stage:** 0. Frame. Feeds Stage 1, Plan (intent/v1/intent.md).
- **Date:** 2026-12-13
- **Method:** five specialist agents worked from one shared briefing:
  - A1 personas and target audience
  - A2 Maine travel agent
  - A3 travel-tech industry analyst
  - A4 content strategist
  - A5 monetization consultant

  I synthesized their work, then an independent skeptic reviewed it (S), and I did a final review. The agent files in research/swarm/ hold the evidence and source URLs; this report cites them as [A1] to [A5] and [S].
- **Labels:** **Fact** (sourced in the agent files), **Estimate** (inputs shown), **Assumption** (needs a test).
- **How to read the $10K figure (Rick, v2.1):** $10K a month in net revenue is an **aspiration for a peak month**, not a pass/fail test. The strategy pushes toward it; decisions are not made on whether a model says it will be reached. Revenue is seasonal: about 71% of modeled year-one revenue falls June to October [A5], so the peak months are June to August.

## 0. Current direction (v2.3, chosen by Rick, 2026-12-13)

This section supersedes the recommendation in sections 1 (item 6) and 7. The research in sections 2 to 6 still stands as evidence.

**Composition (v2.3, Rick):** the core is **C2 (the guide) + a fully automated C5 (the trip planner) + C3 (the in-trip and near-trip companion)**.
- **C5 is automated end to end.** An interactive form captures anchors, dates, party, pace, budget band and priorities. Templates, rules and agentic AI build the plan. There is no required human step; a manual service does not scale and would not clone to other markets.
- **Rick reviews the content, not each plan.** His judgment lives in the verified content graph (town profiles, swaps, verdicts, rules). Plan quality is protected by:
  - automated realism and grounding checks before a plan is shown
  - sampled audits of real plans each week in season
  - traveler feedback and a "something wrong?" button
- **C3 covers the days just before and during the trip:**
  - Near trip: reservation release reminders, the 5-day weather outlook with suggested swaps, cruise days, "what's on this week," what's open.
  - In trip: location-aware picks and Plan B, adapting to feedback, dwell time and new events.
  - Audio narration is an optional later layer, not the core of C3.
- **Built to clone.** The form, templates, rules engine and content schema do not depend on Maine. Each new market needs its own content graph and a credible local voice, which is the open question for expansion beyond Rick's own knowledge.

**The product: an independent Maine coast guide with an adaptive trip companion** (working title "Coast Guide").
- **Free guide layer (acquisition and trust):**
  - town profiles and Town Match (below)
  - "instead of X, try Y" swaps and base verdicts
  - "standard versus smarter" regional briefs
  - an events feed
  - answer pages for the questions travelers already ask
- **Paid adaptive companion (per trip):**
  - starts from what the traveler knows: anchors (Bar Harbor, Portland, Ogunquit), dates, party and style
  - builds a route with bases and alternatives; a realism check runs automatically inside it (Plan Check becomes a mechanic, not a product)
  - keeps adapting:
    - to weather
    - to feedback ("we loved X, the kids didn't like Y")
    - to changes in how long they want to stay
    - to short-term news and new opportunities (a lobster festival this weekend)
  - runs from Plan mode into Here mode
  - automated by agentic AI working from the verified content graph
- **Later add-ons and extensions:**
  - the Acadia logistics module (Alt A)
  - the dog filter (Alt C)
  - a group and multi-generational mode (the start of Alt B)
  - the audio drive (C3)
  - Inn Concierge (C4), which needs outreach
  - premium human service tiers (C5), only for hard cases: large or special-needs groups, special occasions, proven savings, luxury
- **Geography:** whole-coast routes, with Southern Maine (York, Ogunquit, Wells, Kennebunkport) in depth first. Acadia and Portland get thinner coverage at launch because they are the best-covered areas elsewhere.
- **Not the starting point:** a paid planning service at $149+. Rick's view: few travelers pay a substantial planning fee unless the trip is unusually hard (large or special-needs groups, special occasions, proven savings, luxury). Service tiers stay as north stars.
- **Revenue:**
  - a per-trip pass, $19 to $39 (to test)
  - disclosed lodging affiliate links at the base-choice step (which is Town Match)
  - add-ons later

  A $10K peak month is roughly 400 to 500 passes plus affiliate revenue (Estimate).
- **Main risk: getting customers.** The response:
  - free guide pages and Town Match comparisons answer searches travelers already make ("Bar Harbor or Southwest Harbor?", "where to stay instead of Bar Harbor")
  - the email list
  - Rick answering in communities

**Signature feature: Town Match (Rick's idea).** Town profiles matched to a traveler, family or group profile, much as a dating app matches people.
- **Why it fits:**
  - Base choice ("should we stay in this town or that one?", "Bar Harbor is too expensive, where else?") is one of the biggest question clusters (#1 to #7, #25 to #31).
  - Head-to-head town comparisons are what searchers and AI assistants look for.
  - A tourism board cannot rank towns against each other.
  - It reuses the content graph.
- **Town profile (one per town; roughly 40 to 60 coastal towns, Estimate):**
  - character and pace
  - price band relative to neighbors (from sampled rates, sourced)
  - walkability and parking
  - beach or rocky coast
  - food scene
  - crowds by month
  - drive times to the anchors
  - open season
  - fit for dogs, kids by age band, mobility
  - "best for" and "not for"
  - similar towns ("if you like X but not the price")
  - Rick's call
- **Traveler profile:**
  - party (couple, family with kids' ages, group, dog)
  - pace
  - budget band
  - priorities (beach, rocky coast, food, quiet, walkable, nightlife, hiking)
  - anchors
  - month
- **Output:**
  - ranked base towns with reasons and trade-offs
  - alternatives to an expensive or crowded anchor
  - side-by-side comparisons that can be shared
- **Cautions:**
  - Keep the dating-profile idea in the design; test plainer wording for users ("find your base").
  - Label subjective attributes as Rick's call.
  - Source price bands from rate samples, never from scraping.
  - Write "not for" lines fairly; these are towns where Rick knows people.

**Core audience (Rick, brief section 3):** broad across families, couples without kids, and empty nesters and retirees, because their needs are similar and vary more with specific needs and interests than with life stage. Summer vacation planning is the biggest opportunity; fall and the shoulder seasons still matter. The common thread from the research: travelers on a first to third Maine trip, planning a multi-stop coastal trip, who start from one or two anchors and are unsure where else to go.

## 1. Executive summary

1. **A $10K peak month is a stretch for summer 2027 and realistic for summer 2028.**
   - The skeptic puts a $10K peak month in summer 2027 at about 15%, mainly because nothing can launch before February [S].
   - In the base model, peak months pass $10K in spring and summer 2028 [A5]. That model assumes a January launch; a later launch pushes this later into 2028 [S].
   - What moves the peak most: launching before the April to June planning rush, a high-ticket offer that needs few buyers, and summer-weighted lines (lodging affiliate, audio drive) that spike when trips happen.
2. **Target by trip stakes, not by age or season.**
   - The core audience is the **high-stakes coastal planner**: out-of-state visitors on their first to third Maine trip, planning 3+ nights across more than one stop, June to mid-October, mostly aged 35 to 64.
   - Fly-in visitors are the premium subset.
   - Pool: about 300K to 450K travel parties a year (Estimate), still about 100 times the buyers needed [A1, S].
3. **Rick's challenge to the earlier draft was mostly right.**
   - Older adults are a weak target for an "AI app," and nobody should build a single-season product.
   - Averages do not support "shoulder trips are short weekends" for September and October foliage season. Fall does have somewhat more short trips than summer, and the true shoulder months (May, early June, November) are untested.
   - For people aged 50 to 64, paying for an app is untested. They do buy trusted travel content in one-time units [A1, A2, S].
4. **The opening is an independent, critical voice.** VisitMaine.com and the regional tourism sites are promotional: they exist to send traffic to every participating business, so they cannot say "skip it" or rank one town over another. They are not the competitive threat.
   - The real pressure is that a basic AI itinerary is now free everywhere (ChatGPT, Google, Mindtrip, including Mindtrip inside VisitMaine.com) [A3]. Nobody will pay for the itinerary itself.
   - What people pay for is **unbiased judgment**: is this realistic, where to sleep, what to skip, what to do instead, what to do when the plan breaks.
   - The Bangor Daily News caught ChatGPT, Claude and Gemini misstating Acadia's reservation, trail and shuttle facts [A3].
5. **Verified facts are a feature, not a moat** [S]. Retrieval-grounded AI will fix many of those errors. The durable assets are **Rick's name, an owned email list and community trust**, so those become the lead measures.
6. **Recommendation (v2.1, superseded by section 0): service first, software second.**
   - Launch a **"Trip Desk"** in February 2027: an AI-assisted planning service where agentic AI drafts from a verified Maine content graph and Rick edits and signs. Price $149 to $299, with a free realism check as the hook.
   - Productize what clients actually pay for into **"Plan Check,"** a $24 web Trip Pass, by summer 2027.
   - The service needs about 10 times fewer buyers than a pass-only business (about 530 a year versus 5,700), starts without software, and feeds the content graph [S].
   - This changes Rick's framing: the app becomes the second step, not the first.
7. **This is a full-time job in 2027:** about 35 to 50 hours a week in spring and 25 to 35 in summer (Estimate). If Rick takes a full-time role, every date slips about a year.

## 2. What the research found

### 2.1 Rick's hypotheses, tested (revised after the skeptic review)

| # | Hypothesis | Verdict | Key evidence |
|---|---|---|---|
| H1 | Shoulder-season trips are shorter, single-location weekends | **Not supported for Sep to Oct on average; supported for winter; untested for May, early June and November** (medium confidence) | MOT 2025: fall 4.8 nights vs summer 4.9; fall 43% single-region vs summer 46%; fall fly-in 28% vs summer 17%. Same-year 2022: fall had more 1 to 2 night trips (19% vs 13%) and equal first-timer shares (25% vs 24%). MOT's "fall" includes peak foliage. MOT changed its survey in Sep 2025. Winter 2025: 4.2 nights; 58% single-region (2022). [A1, A2, S] |
| H2 | Summer trips are longer, more planned, the bigger opportunity | **Partly supported** | Summer has 2.9 times the visitors and the longest planning lead time (about 60 days). But summer has more repeat visitors, residents and day trips. Summer is the bigger pool; fall has as many high-stakes planners per visitor. [A1, A5] |
| H3 | A one-season product is weaker than a year-round one | **Supported** | Use is episodic in every season. Value comes from serving summer, fall and spring trips with one engine and selling during planning (Feb to May). Cloning to other New England regions adds volume but follows the same summer-to-fall curve. [A1, A3, A5] |
| H4 | Older adults are a weak target for a paid AI app | **Supported for 70+ and for "AI app" positioning; paying for an app is untested at 50 to 64** | At 50 to 64: smartphone 90%, chatbot use 42%. AI for travel planning among 50+ rose to 16%, but 59% of 50+ have no interest in ChatGPT-style platforms. 82% of Fodor's audience is 55+; older travelers buy guides and audio tours in one-time units. [A1, A3, S] |
| H5 | Broad audience, built for a core | **Supported** | Segments overlap. High-pain constraints (kids' exact ages, dogs, mobility, rain) cut across ages and work as filters on one core. [A1, A4] |

### 2.2 How Maine trips are planned, and where they break [A2]

- **Three trip types have three needs.**
  - **Major vacations (5+ nights)** need help choosing bases, nights and drive times.
  - **Getaways (2 to 3 nights)** want one confident pick and "what's open," and pay almost nothing.
  - **Interest trips (Acadia, lighthouses, foliage, dogs)** pay for exact mechanics.
- **Trips break in seven predictable ways.** All can be written as rules without site visits:
  1. the Route 1 time trap (Wiscasset)
  2. Bar Harbor in peak weeks and on cruise days
  3. minimum stays that break one-night-per-town plans
  4. Cadillac reservations (30% released at 90 days and 70% at 2 days, 10 a.m. ET)
  5. fog and rain on ledge hikes
  6. off-season closures
  7. Ogunquit parking
- **The smarter alternative is usually a different base or timing**, not a secret place:
  - Southwest Harbor or Trenton instead of Bar Harbor
  - Rockland instead of Boothbay
  - Portsmouth instead of a Boston gateway night
  - Salem on a September weekday
- **People expect facts free and pay for judgment.**
  - Human advisors charge about $350 for a week of planning, and 55% to 56% charge fees.
  - The digital estimate is $19 to $49 per major trip (low confidence).
- **Rick's edge is real but narrow.** It is strongest on Mount Desert Island (MDI) town rhythms, then Wells and Ogunquit beach logistics. Elsewhere it has to come from sourced rules and community consensus.

### 2.3 The market [A3]

- **Commoditized (never charge for it):** itinerary generation, maps, routing, place lists, reviews, collaboration, offline storage, general "near me" answers.
- **Still scarce, for now:**
  - dated operational facts
  - opinionated ranking with alternatives (a tourism office must treat its members equally and cannot say "skip Bar Harbor in August")
  - feasibility judgment
  - Plan B replanning
  - Southern Maine and MidCoast depth
  - a named local voice

  The skeptic's caution applies: the facts are public, so the lasting advantage is the person and the audience [S].
- **Incumbents are consolidating around booking.** Expedia bought Layla, OpenAI acqui-hired and closed Odessia, Mindtrip absorbed Thatch, and Google's Ask Maps (March 2026) now answers "near me" questions.
- **Paid Maine content exists:**
  - Acadia GPS audio tours, $15.99 to $19.99
  - a creator's Acadia itinerary pack, $59 (69 reviews)
  - Moon Coastal Maine, $21.99
  - No audio tour covers the Southern Maine beaches.
- **Assistant apps** (MCP apps in Claude and ChatGPT) offer cheap reach and credibility, not revenue.

### 2.4 Content [A4]

- **One verified content graph, not articles.** It is made of typed units: fact atoms, place cards, swap cards, base verdicts, Plan B cards, rules calendars, route legs and itinerary templates. Each unit records its sources, last-verified date, season window, constraints, confidence and origin (official, community consensus, Rick's memory or Rick-verified).
- **The pipeline:**
  - a registry of about 300 approved public URLs
  - scheduled ingest
  - agentic AI extraction and drafting
  - confidence scoring and change detection
  - Rick's review queue

  It never scrapes Facebook, Reddit, Google Places or review sites.
- **Give away the units, sell the assembly.** Free cards earn traffic and get cited by AI assistants; paid work fits them to the traveler's own dates and constraints.
- **Load (Estimate):** about 540 units and 1,270 fact atoms for a full launch. That is about 190 hours of Rick's content time, then about 40 hours a year of upkeep. The service-first plan needs a smaller starting set (section 7).
- **Precedent:** Dirt In My Shoes, run by an ex-ranger with a tiny team, sells $29 to $59 park itinerary packs. It took years, 16 parks and a 50,000+ email list to reach six figures a year [A4, S].

### 2.5 Money [A5, S]

- **The A5 pass-led mix:**
  - a $24 Trip Pass with web checkout (fees about 4% versus 15% in-app)
  - a $99 Rick Review
  - lodging affiliate links at the base-choice step
  - an audio drive
  - small Etsy and host-QR lines

  A5 rejects subscriptions, paid placement in rankings, data licensing and sponsorship sales for 18 months.
- **The A5 model, and why it is optimistic.** It assumes a January 2027 launch, which cannot happen because no software is built. It also assumes a traffic curve (12K visitors a month by month 12) that is asserted rather than derived from comparable sites [S]. The skeptic re-ran the model:

| Case | Conversion | Launch | First $10K peak month | $10K 12-month average |
|---|---|---|---|---|
| A5 optimistic | 2.2% | Jan 2027 | Jun 2027 | Mar 2028 (month 15); $8.2K at month 12 |
| A5 base | 1.5% | Jan 2027 | Apr 2028 | About Sep 2028 (month 21) |
| A5 base, launched in May | 1.5% | May 2027 | Later | About month 27; year one about $25.8K |
| Base at 1.0% conversion | 1.0% | Jan 2027 | Later | Not reached by month 30 |
| A5 conservative | 0.8% | Jan 2027 | Never in 18 months | Never in 18 months |

- **Reading:**
  - A pass-only business is knife-edge on one untested number, conversion, and on traffic Rick does not have yet.
  - About 35% of planned traffic depends on Facebook group admins and share cards. The base case should assume group posts carry no links [S].
  - Year-one base revenue of about $47K over roughly 2,200 hours is about $21 an hour before costs [S].

## 3. Recommended target audience

**Core (built for): the high-stakes coastal planner.**
- Out-of-state visitors on their first to third Maine trip, staying 3+ nights across more than one stop, June to mid-October.
- Roughly ages 35 to 64; couples and families. Design for the median visitor, about 52.
- Premium subset: fly-in visitors (17% of summer and 28% of fall visitors in 2025), with the most route complexity and money at stake.
- Pool: about 300K to 450K travel parties a year (Estimate, after applying the first-to-third trip, multi-stop and seasonal filters) [S].
- Trigger moments:
  - flights or lodging booked, about 2 months out
  - posting "is this realistic?" in a Facebook group
  - the Cadillac reservation release window
  - a bad forecast the night before

**Persona sketches [A1]:**
- **"The first big Maine trip."**
  - Who: a couple in their 40s, flying in, 7 nights in late September.
  - Wish list: Ogunquit, Portland, Boothbay, Bar Harbor.
  - Needs: a realistic route, 2 or 3 bases, what to skip, Cadillac and parking right.
- **"The family coastal week."**
  - Who: parents around 40 with kids aged 7 and 11, driving from Philadelphia.
  - Plan: base near Wells, with one push to Acadia.
  - Needs: picks that fit the kids' ages, rain plans, beating the 9 a.m. parking wall.
- **"The second look."**
  - Who: a couple around 60 on their second trip, 8 nights in early October.
  - Wants: "the Maine we missed," meaning Schoodic, Stonington, Lubec and the Midcoast islands, small towns and 2 to 4 mile walks.
  - Prefers cards and maps to chat.

**Broader (served, not built for):**
- active couples 55 to 69
- families of every age band (exact ages as inputs)
- solo travelers
- dog owners and travelers with limited mobility (filters with sourced data)
- photography, food and brewery travelers (interest layers)
- Maine residents and people with a Maine connection (free tier)

**Ignore for now:** cruise passengers, RV-specific planning, Canada-specific features, loyal visitors with 11+ trips as payers, and one-night weekenders as payers.

**Interface rule:** lead with verdicts, cards, maps and sources, with chat as a helper. Never put "AI" in the headline.

## 4. The shared foundation (every concept uses it)

1. **A verified Maine content graph** with dates, sources, confidence and origin on every unit.
2. **Agentic AI as a grounded curator and ranker.** It explains only from vetted units; anything else is labeled as opinion.
3. **A critique engine.** It checks a trip against drive times, minimum stays, opening dates and reservation windows, then proposes swaps.
4. **Rick's labeled voice.** "Rick's call" on verdicts, concentrated where he lived (MDI, Wells and Ogunquit).
5. **Web first.** Mobile web or PWA with web checkout and an email list from day one; an app wrapper later.
6. **Whole-coast routes.** Deep coverage first in Southern Maine and MDI, thin coverage elsewhere, deepened over time.
7. **Independent by design (added v2.1).** The product is the unbiased alternative to promotional sources:
   - no paid placement or "featured" listings, ever
   - a published method for how places are ranked and when the verdict is "skip"
   - affiliate links disclosed, shown after the verdict, and never allowed to change a ranking
   - the right to say "skip" about places Rick likes or knows people at, including in his home towns

## 5. Concepts

Working titles only. All concepts are scored standalone in section 6.

### C1: "Plan Check" (critique-first trip planner)
- **What it is:** paste or build your Maine trip and get an honest local verdict: what is realistic, where to sleep, what to cut, what to do instead, and a Plan B for every day.
- **Audience and job:** the core audience. Answers "Is this realistic?" and helps choose a base.
- **Form:** mobile web and PWA, with an offline Here mode during the trip. An app wrapper comes later; an MCP app serves as a discovery channel.
- **Free:** a realism score with the top 3 problems on a shareable card; base comparisons; swap cards; the Cadillac and cruise calendar with reminders.
- **Paid:** a $24 Trip Pass covering:
  - the full critique and re-sequencing
  - a base-and-nights optimizer
  - booking-calendar alerts
  - Plan B packs
  - offline Here mode
  - a printable trip book
  - sharing with up to 6 travelers

  Plus a group pass and a gift pass.
- **Path to a $10K month:** about 475 passes in that month at about $21 net each (Estimate). The timing rests on unproven traffic and conversion (section 2.5).
- **Rick's load:** heaviest software build of any concept, plus content and traffic work.
- **Biggest risk:** conversion and traffic, plus free tools copying the format.

### C2: "Coast Guide" (opinionated local guide, content-led)
- **What it is:** an independent, opinionated guide to the Maine coast, delivered by website, newsletter and app, with "standard versus smarter" briefs for each region.
- **Paid:** regional trip packs at $19 to $39 and an annual edition.
- **Path to $10K:** about 330 packs a month at $30 net. The model works, as the Dirt In My Shoes precedent shows, but it took years and a large list. Realistically 24 to 36 months.
- **Biggest risk:** search traffic shrinking under AI summaries.
- **Fit:** closest to the Rick Steves inspiration; weakest use of Rick's software skill.

### C3: "Route Companion" (in-trip, location-aware drive guide)
- **What it is:** a GPS-triggered audio and card guide for the drive, with Plan B alerts.
- **Where it applies:** Rick's goals include in-trip optimization.
- **Paid:** $14.99 to $19.99 per route, sold in the app and on Viator, AAA and Expedia.
- **Path to a $10K month:** about 900 units in that month. Unlikely as a standalone business, but its sales land in the peak months.
- **Change after review:**
  - Test on VoiceMap (a 50% royalty, its own marketplace, no custom app needed) before building anything.
  - Reconsider the route. Visitors are told to avoid Route 1, so a Southern Maine shore loop (York, Ogunquit, Kennebunkport) is a better first test.
  - GPS audio means driving the route once, which is light on-site work [S].

### C4: "Inn Concierge" (embedded, B2B2C, self-serve)
- **What it is:** a free QR-code microsite and SMS "what now?" concierge that inns and rental hosts hand to their guests, with the Trip Pass and affiliate links behind it.
- **Paid:** hosts pay $12 a month for a branded version.
- **Path to $10K:** about 830 paying hosts out of about 21,500 Maine short-term rental listings. Free host guidebooks compete with it, and the A5 base reaches 60 paying hosts by month 18.
- **Fit:** uses Rick's B2B2C experience, but works as a distribution channel, not a business.

### C5: "Trip Desk" (AI-assisted human planning service, then software) **[Added after skeptic review; recommended first]**
- **What it is:** a planning service. The traveler fills in a form; agentic AI drafts a plan from the verified content graph; Rick edits, signs and sends it with a short video walkthrough. Everything runs asynchronously, with no sales calls.
- **Tiers:**
  - $149 for a critique and base plan
  - $299 for a full 7 to 10 night plan with a booking calendar, Plan B and one in-trip check-in
  - a free realism check as the hook
- **Why it is faster:**
  - A $10K peak month needs about 45 to 50 clients.
  - A $10K 12-month average needs about 530 clients a year at an average of about $225. The pass needs about 5,700 buyers a year (Estimate).
  - The human-advisor anchor is about $350 a week [A2].
  - It can launch in February 2027 with a form, a document template, Stripe and the starter content graph.
- **What it feeds:** every engagement adds to the content graph and the critique rules. The software then productizes what clients actually paid for, and Plan Check becomes the low tier.
- **Capacity limit:** about 2 to 2.5 hours per client, so 530 clients a year is about 1,200 hours.
  - The service alone tops out near the goal.
  - Productizing (C1) and raising prices are how it grows past that.
- **Optional upside:** joining a host agency such as Fora lets advisors keep a share of hotel commissions. Whether Maine inns pay commission that way is an **Assumption**; check 20 target properties [S].
- **Biggest risk:** Rick's time, and buyers who expect a human to be available at peak.
- **Fit:**
  - It is the purest form of Rick's local judgment and close to the guidebook-writer-as-advisor spirit.
  - It departs from an app-first framing; the app arrives in phase 2.

## 6. Alternative concepts (different from the framing so far)

### Alt A: "Acadia Copilot" (a narrow logistics utility)
- **What it is:** it owns the most painful 48 hours of an Acadia trip: Cadillac release alerts, parking fill patterns, the shuttle, the cruise-day calendar, fog Plan B and "missed it, now what."
- **Paid:** a free calendar and a $9.99 season alert pass.
- **Path to $10K:** about 1,000 passes a month.
- **Risks:**
  - The park service and Recreation.gov own the facts and could improve their own tools.
  - Recreation.gov's terms must allow alert services (Assumption).
- **Verdict:** best as the free email-list builder inside C5 and C1.

### Alt B: "Big Family Maine" (multi-generational and reunion trips)
- **What it is:** C5's service specialized for the hardest trip: three generations or 9+ people. It covers houses near the right base, accessibility, plans for each kid's age and group meals.
- **Who buys:** often an adult child planning for their parents. 30% of travelers aged 70+ say younger relatives plan more of their trips [A1].
- **Paid:** $199 to $349, plus vacation-rental affiliate commissions.
- **Risks:** summer-heavy; group organizers are hard to find; slow decisions.
- **Verdict:** launch as a C5 tier rather than a separate brand.

### Alt C: "Coast with the Dog" (a constraint niche that clones across New England)
- **What it is:** a coastal guide for traveling with a dog: beach dog seasons and hours by town, trail rules, lodging, patios. It starts in Maine and clones to the NH Seacoast, North Shore and Cape.
- **Why it is different:** a niche defined by a constraint rather than a place, and a natural test of the clone template. Dog owners also travel in the shoulder months.
- **Risks:** Maine market size is unverified, and rules vary by town and change by season, so there are many facts to keep current.
- **Verdict:** a good second product to prove the clone template once the core works.

### Concept scoring (all eight scored standalone; revised after review)

Scale 1 to 5 (5 is best). Weights: stated problem 1.5, audience size 1.0, willingness to pay 1.25, solo feasibility 1.25, reach without sales 1.25, peak-month potential 1.5, defensibility 1.0, passion and style fit 0.75. Maximum 47.5. (v2.1: "time to $10K" became "peak-month potential"; C1 and C3 each rose one point because summer-weighted sales lift their peak months.)

| Concept | Problem | Size | WTP | Solo | Reach | Peak | Defend | Fit | **Weighted** | Equal weights (max 40) |
|---|---|---|---|---|---|---|---|---|---|---|
| C5 Trip Desk | 5 | 3 | 4 | 3 | 3 | 4 | 4 | 5 | **36.75** | 31 |
| C1 Plan Check | 5 | 4 | 3 | 2 | 3 | 3 | 3 | 4 | **32.00** | 27 |
| Alt B Big Family Maine | 4 | 2 | 5 | 3 | 2 | 3 | 4 | 4 | **32.00** | 27 |
| C3 Route Companion | 4 | 2 | 4 | 3 | 4 | 2 | 3 | 4 | **30.75** | 26 |
| C2 Coast Guide | 4 | 4 | 3 | 2 | 3 | 2 | 3 | 5 | **29.75** | 26 |
| Alt A Acadia Copilot | 3 | 4 | 2 | 4 | 4 | 2 | 2 | 3 | **28.25** | 24 |
| Alt C Coast with the Dog | 3 | 2 | 3 | 2 | 4 | 2 | 4 | 3 | **27.00** | 23 |
| C4 Inn Concierge | 3 | 3 | 2 | 3 | 2 | 1 | 2 | 2 | **21.25** | 18 |

**How much to trust the ranking:**
- C5 leads under both weightings.
- The middle of the table (C1, Alt B, C3, C2) is within 3 points and could reorder with small score changes, so treat that order as fragile.
- C1 scores lower here than in draft v1 because it is now scored standalone, without the audio, host and affiliate revenue that A5 bundled with it [S].

## 7. Recommendation (v2.1, superseded by section 0): one product, built in three phases

**Phase 1, January to April 2027: "Trip Desk" and the list.**
- Build the starter content graph:
  - Southern Maine and MDI at depth
  - whole-coast route legs and 7-night templates
  - the rules calendar
  - about 200 to 250 units
- Launch C5 in February with a form, a document template, Stripe and a video walkthrough.
- Run the free realism check and the free Acadia and cruise calendar (Alt A) as list builders.
- Answer itinerary posts in Facebook groups and Reddit personally, after asking group admins. Disclose the business in your profile.
- Publish the AI accuracy benchmark in February as a press hook.
- Run the A5 fake-door test for a $19, $29 or $39 Trip Pass in parallel.

**Phase 2, May to October 2027: productize into "Plan Check."**
- Ship the Trip Pass (C1) as the self-serve tier built from what Trip Desk clients valued.
- Keep Trip Desk as the premium tier, with Alt B as a "group trip" option.
- Add offline Here mode and Plan B packs.
- Test one audio route on VoiceMap (C3).
- Use lodging affiliate links at the base-choice step, disclosed and never affecting rank.

**Phase 3, 2028: scale and clone.**
- Grow the pass through search and assistant citations built from a year of answered questions.
- Clone the template to a second region or niche (the NH Seacoast, or Alt C).
- Treat C4 and the MCP app as distribution channels.

**Aspiration (v2.1):** a $10K peak month, pushed toward in summer 2027 and expected by summer 2028 if the signals below are healthy. The plan is tuned for peak months:
- Trip Desk live by February, so client volume is in place for the April to June planning rush.
- The Plan Check pass live by May, before peak planning ends.
- Lodging affiliate links and the audio drive in place by June, since both earn when trips happen.
- A gift pass for November and December, so the off-season is not empty.

**Learning checkpoints (by April 30, 2027), to redirect effort, not to stop the project [S, revised v2.1]:**
- Under 10 paid Trip Desk clients: change the offer, price or channel before building more software.
- Pass presale conversion under 0.5%: make the service and affiliate the engine and the pass a low tier.
- Main Facebook groups refuse any tool-builder presence and search demand is under 5K a month: lean on marketplaces, search and the email list.

**Optional single partnership:** cut by Rick (2026-12-13). No media partnership is planned.

## 8. Rick's hours (Estimate)

| Period | Content graph | Client work (C5) | Software build | Community and newsletter | Support and fixes | **Total per week** |
|---|---|---|---|---|---|---|
| Jan to Feb 2027 | 10 to 12 | 0 to 3 | 6 to 10 | 3 to 4 | 0 to 1 | **20 to 30** |
| Mar to May 2027 | 6 to 8 | 8 to 18 (15 to 35 clients a month) | 12 to 18 (Plan Check v1) | 4 to 6 | 2 to 3 | **35 to 50** |
| Jun to Oct 2027 | 3 to 4 | 8 to 15 | 5 to 8 | 4 to 5 | 3 to 5 | **25 to 35** |
| Nov 2027 to Jan 2028 | 2 to 3 | 2 to 4 | 8 to 12 (next season) | 2 | 1 | **15 to 22** |

- Audio production (one route) adds about 40 to 60 hours in the shoulder months.
- **Planning assumption (Rick, 2026-12-13): about 20 hours a week.** The table above is the effort the v2.1 plan would take. At 20 hours a week, scope v1 tightly: Southern Maine town profiles and Town Match, whole-coast route legs, the automated planner, and the email list. Leave in-trip adaptation, the events feed and add-ons for later intents. Expect the $10K peak-month aspiration to land in summer 2028 rather than 2027.
- This is a full-time job in spring 2027. If Rick takes a full-time role, run Phase 1 only, cap clients at about 10 a month, and expect the peak-month aspiration to move out about a year.

## 9. Trust, liability and community ethics (added after review) [S]

- **Liability:**
  - Form an LLC.
  - Limit the remedy in the terms to a refund, and get a professional liability quote (Assumption: low four figures a year).
  - Take safety advice (ledge trails, tides, weather) from official sources word for word, never improvised.
  - Put "confirm before you go" on volatile facts.
  - Say "dated and sourced," never "guaranteed."
- **Rick's name:**
  - A signed plan ties every error to him personally, so the 48-hour fix promise and a public change log are part of the product.
  - Any "Rick's memory" claim stays labeled until a public source confirms it.
- **Community ethics:**
  - Ask the group admins before launch and disclose the business.
  - Give back: a free monthly critique thread, and the free calendar credited to the community.
  - Never DM-sell. Never republish or quote members' posts.
  - Learning from patterns in public questions is fine; repackaging people's answers is not.
- **Affiliates:** disclose them under FTC rules, and never let commission affect a ranking.

## 10. Skeptic review: what changed

All 14 findings and the missed concept were accepted; two were adjusted (finding 6 and the missed concept).

| # | Finding (severity) | Decision | Where it changed the report |
|---|---|---|---|
| 1 | The headline misread the 12-month window (critical) | Accepted | Goal metric defined up front; executive summary items 1 and 6 |
| 2 | A January 2027 launch is impossible (critical) | Accepted | Phased plan with a February service launch (section 7) |
| 3 | The traffic curve is asserted (critical) | Accepted | Labeled low confidence; zero-group-link base case; Keyword Planner check is a learning checkpoint |
| 4 | 1.5% conversion is optimistic (major) | Accepted | 1.0% sensitivity shown; conversion to be measured by source |
| 5 | Rick's hours were understated (major) | Accepted | New hours table (section 8) |
| 6 | Scoring favored the recommendation (major) | **Accepted, adjusted** | All concepts scored standalone, with equal-weight sensitivity. I scored Alt B 32.0 rather than the skeptic's 35.75, because group organizers are hard to reach (reach 2) and the niche is smaller. |
| 7 | H1 was overstated (major) | Accepted | H1 verdict reworded, medium confidence |
| 8 | H4 was overstated (major) | Accepted | H4 verdict reworded |
| 9 | The core pool was miscalculated (major) | Accepted | 300K to 450K parties |
| 10 | Verified facts are not a moat (major) | Accepted | Executive summary item 5; lead measures |
| 11 | Liability was underplayed (major) | Accepted | Section 9 |
| 12 | Facebook dependence and community ethics (major) | Accepted | Sections 7 and 9 |
| 13 | Audio demand and route choice (minor) | Accepted | C3 revised |
| 14 | Inconsistencies (minor) | Accepted | Fly-in share fixed at 28% (fall 2025). Purchase seasonality to peak April to June is noted for the Plan stage model. |
| Missed concept | Trip Desk, service first | **Accepted, adjusted** | Added as C5 and recommended first. The skeptic's "about 300 clients a year" for a $10K average was corrected to about 530 clients a year at about $225 average; about 300 a year fits a $10K peak month. |

**Rick's feedback (v2.1, 2026-12-13):** (1) $10K a month is an aspiration for a peak month, not a pass/fail metric, so the goal framing, the scoring criterion and the gates were changed to push toward a peak month. (2) VisitMaine.com and similar tourism sites are promotional and cannot give critical assessment, which makes an unbiased source the opportunity; this became shared-foundation item 7.

**Lead measures (replacing pageviews):**
- email subscribers by trip month
- paid clients and passes
- share of plans changed by the critique
- referrals and repeat recommendations in groups
- critique accuracy on the top-100 benchmark

## 11. Inputs for the Plan stage (intent/v1/intent.md)

- **Problem (Rick's words):** "Travelers to Maine struggle to figure out where to go on their Maine vacation."
- **Proposed outcome:** a realistic, opinionated trip plan with alternatives to the obvious stops and a Plan B, trusted because every fact is dated and sourced and a named local stands behind it.
- **Scope of the first change (intent v1, per section 0):**
  - the free guide layer with Town Match: Southern Maine towns in depth, other coastal towns as thinner profiles
  - the adaptive companion v1: anchors, dates and party in; route, bases, alternatives and an automatic realism check out; weather Plan B
  - the email list
- **Future intents (conceptual):**
  - in-trip adaptation (feedback, dwell time, events feed)
  - Here mode
  - the Acadia logistics module
  - the dog filter
  - group and multi-generational mode
  - the audio drive
  - Inn Concierge
  - premium human service tiers
  - the clone template (NH Seacoast, North Shore)
- **Success measures (the product works for the user):**
  - plan accuracy on the top-100 benchmark
  - share of plans changed by the critique
  - client satisfaction and refund rate
  - Plan B use during trips
- **Business signals:** the learning checkpoints in section 7; the aspiration is a $10K peak month.
- **Open questions to carry into Plan:**
  1. Real conversion and price by age band (fake-door test).
  2. Facebook group admins' rules (ask in January).
  3. Search demand for the 40 answer-page queries (Keyword Planner).
  4. Fact change rate (track 200 atoms for 60 days).
  5. Whether a host-agency commission applies to Maine inns.
  6. Recreation.gov terms for alert services.
  7. Data for the true shoulder months (May, early June, November) from MOT.
- **Decided (v2.2):** the direction in section 0; whole-coast routes with Southern Maine in depth; no paid planning service at the start.
- **Also decided:** core audience per brief section 3; no media partnership; a planning assumption of about 20 hours a week.

## 12. Evidence files

- research/swarm/BRIEFING.md (the shared briefing given to every agent)
- research/swarm/agent1-personas.md
- research/swarm/agent2-travel-agent.md
- research/swarm/agent3-industry.md
- research/swarm/agent4-content.md
- research/swarm/agent5-monetization.md
- research/swarm/skeptic-review.md
- research/swarm/report-draft-v1.md (the version the skeptic reviewed)
