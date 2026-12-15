# Shared briefing: Rocky Coast Travel Planner research swarm

Date: 2026-12-13. Read this whole file before starting. It applies to every agent.

## The project

Rick Allen (Rocky Coast Labs, a one-person studio) is planning a product that helps travelers to Maine, and later coastal New England, plan their trip and get the most out of it. The project is in Stage 0 (Frame) of an AI-native SDLC. Your output feeds a single research report that Rick will use to choose a concept and write the product intent for the Plan stage. Agents in later SDLC stages will reuse the report, so be precise, sourced and practical.

## Rick's goals (his words, lightly condensed)

- Help travelers to Maine with travel planning and getting the most from their trip: planning the itinerary, where to go, what to do, and in-trip optimization.
- Many people know a few high-profile destinations (Boston, Portland, Bar Harbor and Acadia) but are not sure where to go or what alternatives to consider.
- Build a product that makes money. After ramp-up, **$10,000 per month in revenue** counts as success. Ramp-up: **6 months is ideal, 12 months is acceptable.**
- Inspiration: Rick Steves and "Europe Through the Back Door". Rick leans toward that style: independent, local, beyond the obvious, practical, opinionated. The "through the back door" phrase must not be used or imitated in names. The approach can inspire; the branding cannot.
- Personal motivation: Rick grew up in Bar Harbor and spent summers in Wells. He knows Maine well. That local knowledge is a real asset.

## Constraints

- Solo builder. No staff for business development, partnerships or sales. No dedicated writers or content developers.
- No on-site research. Rick cannot review each attraction, restaurant or lodging in person.
- Rick is a senior product manager and hands-on builder (Claude Code, Cursor, Replit, Lovable). Building software is cheap for him; sales, partnerships and field content are expensive.
- The product uses agentic AI as a curator and ranker of vetted information, not as a free-form generator. Hallucinated travel facts are a trust killer.

## Rick's answers to scoping questions

1. **Monetization:** nothing is off limits if legal and ethical. Ads, affiliate links, subscriptions, one-time purchases, sponsorships and selling to businesses are all in scope. Weigh each against the no-business-development constraint.
2. **Form factor:** it does not have to be a downloaded app. Explore mobile web, microsites (for example reached by QR code), text or SMS, embeds, apps inside AI assistants, and other creative options. Rick expects an app, or web with an app option, to be part of every concept.
3. **Timeline:** 6-month ramp ideal, 12-month acceptable.
4. **Geography:** Maine first. Expanding to coastal New England (NH Seacoast, Massachusetts North Shore and beyond in New England) is fine. A template that can be cloned to other New England regions is a good idea. Regions outside New England (Mid-Atlantic beaches, the Southeast and so on) are NOT acceptable for the MVP.
5. **Output** stays internal, for Rick and for agents later in the SDLC.

## Hypotheses to test, not assume

Rick challenged an earlier draft that made shoulder-season couples aged 55+ the primary persona. Test his counter-hypotheses with evidence and report which hold:
- **H1.** Shoulder-season trips tend to be shorter, single-location and weekend getaways.
- **H2.** Summer and peak-season trips are longer, higher-investment and more heavily planned, so they are the larger opportunity.
- **H3.** A product tied to one season is a weaker strategy than one used year-round.
- **H4.** Older adults are a weak target for an AI-assisted, paid app: they skew toward late adopters who plan with older methods and are hard to get to download and pay.
- **H5.** The best target is broad, with a core audience the product is built for, but usable by a wider set of travelers.

## Evidence already gathered (do not redo; build on it, and correct it if you find better)

- **Maine Office of Tourism (MOT), Fall 2025 (Sep to Nov):**
  - average visitor age 55; 26% aged 55 to 65, 25% over 65
  - 45% traveled as a couple, 16% alone, 13% with children under 18, 10% as a family without children
  - 26% first-time visitors; 32% had visited 11+ times
  - typical stay 4.8 nights; 34% stayed 5+ nights; 43% stayed in a single region
  - regions visited: Greater Portland 43%, Maine Beaches 41%, MidCoast 38%, DownEast and Acadia 33%
  - planning started 58 days ahead on average
  - top pre-trip sources: friends and family 38%, social media 33%, mapping sites 33%; 21% used a trip planning app in market
  - Source: https://motpartners.com/wp-content/uploads/2026/02/Maine-Office-of-Tourism-September-2025-November-2025-Visitor-Tracking-Report-FINAL.pdf
- **MOT, summer 2022 overnight visitors:** median age 47; 34% aged 55+. 2022 overall: 18% of parties included someone under 18. MOT publishes seasonal and regional reports at motpartners.com. Summer 2025 and annual 2025 reports likely exist; find summer trip length and party mix to test H1 and H2.
- **MOT, 2024:** 78% of visitors drove to Maine. 2025: 14.15 million visitors, $9.37 billion direct spending.
- **Acadia:** about 4 million visits in 2025; Cadillac Summit Road needs a vehicle reservation from late May to late October; parking fills by about 9 a.m. in peak season; the Island Explorer shuttle added spring service in 2026. A federal ruling in May 2026 limited Bar Harbor's 1,000-passenger daily cruise cap to July and August.
- **Older travelers and tech:**
  - Phocuswright (2023): 14% of travelers 55+ used social media for trip decisions, versus 81% under 35; those 55+ who do use social media mostly use Facebook.
  - AARP via PhocusWire (Sept 2025): 98% of travelers 50+ are aware of AI, 8% have used it for trip planning, 40% cite privacy concerns.
  - Amadeus (2025): baby boomers' use of AI for travel ideas grew faster than any other group's.
- **Social question research:** `context/top-100-questions.md` in this folder. 100 real planning questions from Maine Facebook groups and the web, Mar to Oct 2026. The recurring clusters:
  - itinerary critique ("is this realistic?")
  - base choice as a trade-off between price and drive time
  - Cadillac Mountain and Acadia parking mechanics
  - families by exact age
  - seasonal timing as a decision
  - rain, fog and bug replanning
  - "one best pick" food questions
  - hidden gems framed as constraints
  - dogs, mobility and solo travel as primary constraints
  - "what do I do when the plan breaks"
- **Known gaps in that research:**
  - about half of it is about Acadia
  - the Southern Maine coast (Ogunquit, Wells, Kennebunkport), where a prototype would start, is barely covered
  - most posts don't say who is traveling
  - Reddit is not included: r/Maine pushes visitor questions into a megathread; r/AskMaine, r/portlandme and r/acadianationalpark are active
- **Where planning happens:** Facebook groups, Reddit, TripAdvisor forums (still active), Fodor's Travel Talk, Cruise Critic, RV forums, NPS and Recreation.gov, Visit Maine, chamber guides, local news, Down East and Yankee magazines, AI trip planners and paid audio driving tours.
- **Earlier product thinking (Rick, Aug 2026):**
  - a dynamic, context-aware guide, not a static guidebook tree and not just a chat box
  - "Plan mode" (before the trip) and "Here mode" (on location)
  - a content pipeline: ingest, synthesize with AI, confidence-score, human verify
- **Brief, out of scope:** not a booking site that favors booking over guidance; does not compete with local restaurant guides aimed at residents.

## Evidence standard (all agents)

- Use web research. Prefer sources from 2025 and 2026. Use WebSearch with mode "standard" by default, and "extended" only when standard results are thin. Many pages can be read with WebFetch. Reddit is blocked to fetch tools: use search snippets or mirrors.
- Label every material claim as **Fact** (with a source URL), **Estimate** (show the inputs) or **Assumption** (say how to verify it).
- Give a confidence level (high, medium or low) for each key finding.
- Name what would change your conclusion.
- Be specific to Maine where you can. Generic travel-app advice is low value.
- Respect the constraints. A recommendation that needs a sales team, partnerships or on-site reviews must say so plainly and offer a solo-feasible version.

## Writing rules

- Plain, direct English. No em-dashes. Say "agentic AI" when describing the AI's role in the product.
- Working titles only for any concept or product name. Do not use or imitate "back door".
- Do not spawn other agents.

## Output

Write your full analysis as markdown to the output path given in your task, 1,800 to 3,000 words, with these sections in order:
1. Bottom line (5 to 8 bullets)
2. Analysis (your role's body)
3. Hypotheses H1 to H5: which your evidence supports or contradicts (skip any you have no evidence on)
4. Implications for concepts (what a winning concept must do, and what it must avoid)
5. Open questions and how to resolve them
6. Sources (URL list)

Then reply with a summary of no more than 200 words and the output path.
