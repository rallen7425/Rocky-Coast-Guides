# Intent v1: Content foundation and town profiles

- **Title:** Rocky Coast Travel Planner, intent v1: content foundation and town profiles
- **Author:** Rick Allen (originator and product owner); drafted by Claude
- **Status:** Accepted (Rick, 2026-12-15)
- **Version:** 1.0
- **Date:** 2026-12-15
- **Source:** brief.md (accepted 2026-12-13); research/concepts-report-2026-12-13.md (sections 0 and 11); research/intent-candidates.md; research/eval-questions.md; research/town-list.md; Plan decisions with Rick on 2026-12-15 (section 14)
- **Labels:** **Fact** carries its source. **Assumption** carries its ID and how to verify it. **Estimate** shows its inputs.

## 1. Problem (Rick's words, brief.md section 1 and 2)

> Travelers to Maine struggle to figure out where to go on their Maine vacation. Most fly into either Boston or Portland and plan to drive to Bar Harbor, but want to stop in interesting coastal towns along the way.

> Beyond a few high profile towns, travelers are overwhelmed by where to go.

> Travelers need a better source for planning.

## 2. Proposed outcome

**For the MVP (intents v1 to v5):** a traveler who knows one or two anchors picks a traveler persona, adds a few details, and gets towns that fit them and a realistic itinerary, then refines it with an AI planning guide. They can save the suggested itinerary to their own account and come back to edit, revise and refine it. Every fact is dated and sourced, and a named local stands behind the verdicts.

**For this change (v1):** the foundation the MVP runs on, live in production at an unlisted URL:
- a content web site that works on desktop, phone and iPad, with a state overview, a page for each of the five regions, and town profiles for the 8 v1 towns
- a content schema, knowledge base and content system that hold every fact with its source and last-verified date, built so persona matching (v2), static itineraries (v3), the AI planning guide (v4) and saved itineraries (v5) can use it without collecting the content again
- an admin site where Rick reviews, corrects and approves content before it publishes
- an eval harness that tests the knowledge base against the eval question set

## 3. Success measures

v1 has no traveler-facing AI and no external users, so its measures test whether the content and the knowledge base work for the traveler. Traveler behavior measures (use of alternatives, sign-ups, reported errors) start at the MVP beta.

| # | Measure | Numerator / denominator | When | Target |
|---|---|---|---|---|
| M1 | **Knowledge base answers the v1 eval subset at the release bar.** An agent answers each question using only the knowledge base, and the answers are graded G1 to G10 (research/eval-questions.md). | Questions passing / questions in the v1 subset | Each build before Rick's review; final at v1 acceptance | Release bar (proposed in research/eval-questions.md): pass on G1 and G8 for 100%; pass or partial on the rest for at least 90% |
| M2 | **Out-of-scope questions are redirected, not invented.** Planning and critique questions that v1 cannot answer get a clear "not covered yet" rather than a made-up plan. | Questions passing G10 / out-of-scope questions run | Same as M1 | 100% |
| M3 | **Every published fact is dated and sourced.** | Published fact fields with a source and a last-verified date / all published fact fields | At v1 acceptance | 100% |
| M4 | **Content is complete for v2 and v3.** Each v1 town has every field the schema marks required, including the fields v2 and v3 will need. | Required fields filled and approved / required fields, across 8 towns | At v1 acceptance | 100% |
| M5 | **The site is fast and usable on phone, iPad and desktop** (reliability and latency). | Pages meeting the agreed performance and layout checks / pages tested | Each build | All pages; the thresholds are set in Design |
| M6 | **Agentic AI drafts are good enough to scale** (downstream signal). | Drafted facts Rick approves without change / drafted facts reviewed | Pilot (Ogunquit) and each later town | Tracked, no target yet; the pilot sets the baseline (A1) |
| M7 | **Content reads as written by a person, in the house voice.** Each page passes the automated checks in the content voice and rules (item 11 in section 5) and Rick's read-through. | Published pages passing both / published pages | Each page before it publishes | 100% |

**The v1 eval subset (initial; Design tags the full set):**
- **In scope:** questions answered from the state, region or town pages and points of interest for the 8 v1 towns.
  - Set A: A004, A006, A007, A026, A028, A029, A061, A062, A064
  - Set B: B01, B02, B03, B06, B07, B14, B15, B17, B25
  - Set C: C02, C07, C09, C10, C11
- **Out of scope, graded on G10:** the plan, route and critique questions, for example A008, A012, A016 to A024 and B19 to B24.
- **Partly in scope:** questions that need a town outside v1 are graded on the v1 town only:
  - A001, A002, A003, B11 and B12 ask for alternatives to Bar Harbor (Ellsworth, Trenton, Southwest Harbor)
  - B13 compares Camden with Rockland

  G6 (offers alternatives) cannot pass on these until those towns arrive in v3. This follows from D2 (section 14).

## 4. Affected users and systems (brief section 4: consumers of the capability)

| Who or what | What it needs from v1 | What breaks if v1 fails |
|---|---|---|
| Rick, as author and reviewer | A review queue, sources beside each drafted fact, and an easy way to correct and approve | Content slows to his typing speed; errors slip through |
| Agentic AI drafting agents | An agent-ready town content template, the approved source registry and the schema | Drafts are inconsistent or unsourced |
| v2 persona matching | Persona-fit attributes for each town, with reasons and Rick's call | v2 has to collect content again |
| v3 static itineraries | Drive times, season windows, minimum stays and points of interest | Itineraries are unrealistic (fail G3) |
| v4 AI planning guide | A knowledge base with provenance on every unit, so answers are grounded | The AI repeats the errors general assistants make (brief section 2) |
| v5 user identity and saved itineraries | Stable IDs for towns, villages and points of interest, so a saved itinerary still points at the right content after that content is updated | Saved trips break or show stale content when a profile changes |
| Travelers at the MVP beta (families, couples without kids, empty nesters and retirees; brief section 3) | Honest, current town profiles that read well on a phone | The core promise (independent, dated, sourced) fails |
| Summer Village Life and future village apps (Fact: Summer Village Life is a live PWA for The Cottages at Summer Village in Wells; its Guide tab, "Rocky Coast Guide," was designed to stand alone; Rocky-Coast-Guides/CLAUDE.md) | Regional content (beaches, restaurants, attractions, day trips) from the same knowledge base, instead of hand-seeded content | The Guide tab and the guide drift apart and are maintained twice |
| The clone to other New England markets (later) | A schema with nothing Maine-specific built in | Each market needs a rebuild |

## 5. Scope for this change

**In scope:**
1. **Public site (unlisted until the MVP beta: reachable only by its URL, with no login),** responsive on desktop, phone and iPad:
   - state overview
   - five region pages: Southern Maine coast; Portland, Casco Bay and surroundings; MidCoast; Bar Harbor and Acadia; DownEast
   - 8 town profiles (below)
   - entries for points of interest that do not need a town page
2. **The 8 v1 towns** (Rick, 2026-12-15):
   - Southern Maine: Ogunquit; Wells; the Kennebunks (Kennebunk, Kennebunkport and Cape Porpoise as one profile); Old Orchard Beach
   - Other regions: Portland; Boothbay Harbor; Camden; Bar Harbor
3. **Points of interest:** places worth an entry that do not need a town page, such as a beach, an attraction (Funtown Splashtown USA in Saco, per Rick), a park, or a conveniently located hotel. Each is tied to a town or region. Design decides which types come in v1 (open question 3).
4. **Town profile template** in the dating-profile style (best for, not for, if you like X), designed in Design. Starting draft: design-inputs/town-profile-template-draft.md.
5. **Town content profile:** the baseline information collected for each town, written as a template an agentic AI agent can use to draft a town's profile from approved sources and flag what is missing. The template carries the content voice and rules (item 11), so every draft starts in the house voice. Designed in Design.
6. **Content schema** with entity types for state, region, town or town group, village sub-entry and point of interest, and source and last-verified date on every fact. It carries the fields v2 to v5 need from day one, including stable IDs that saved itineraries can point to. It marks which fields hold prose, so those fields must pass the content voice and rules checks (item 11) before they publish. Designed in Design.
7. **Knowledge base and content system:** the source registry, agentic AI drafting, change detection, a review queue and publishing. The strategy is set in Design.
8. **Admin site** for reviewing, correcting and approving content and for seeing coverage and freshness.
9. **Eval harness:** runs the v1 eval subset against the knowledge base and reports M1 and M2.
10. **Production deployment at an unlisted URL** so Rick can test and evaluate each stage. There is nothing sensitive on the site, so the public site has no login or other protection (Rick, 2026-12-15).
11. **Content voice and rules:** the tone, the writing rules, and the steps that keep published content from sounding AI-generated. The intent lists what this covers; Design sets the details and Build applies them:
    - a voice guide in Rick's voice, with examples of good and bad passages
    - a list of banned phrasings and patterns (stock AI words, inflated claims, promotional language, repeated sentence shapes)
    - an automated check on every agentic AI draft against that list
    - a humanizer pass (Rick's existing humanizer skill is a starting point)
    - Rick's read-through before anything publishes

**Order of work inside v1 (proposed):** pilot one town (Ogunquit) end to end through the template, the agentic AI drafting, admin review and publishing; then the other three Southern Maine towns; then the four towns in the other regions; then the region and state pages.

**Out of scope for this change:**
- persona selection and matching (v2)
- itineraries of any kind (v3)
- an AI planning guide or chat for travelers (v4)
- manual filters and static town comparison tools (rejected, section 14)
- user accounts and saved itineraries (v5)
- payments and the Trip Pass
- email sign-up and any access for external users
- York, Biddeford and Saco, and every other town (v3 and later)
- booking

## 6. Future intents (conceptual; each is drafted and accepted on its own)

**Inside the MVP (all unlisted until the beta):**
- **v2, persona matching:** a set of traveler personas (for example "family with two preschool kids," "active empty nesters," "dog-loving couple, no kids"), each matched to the 8 towns with reasons. Design input from Rick: a grid of about 12 personas (3 by 4), then a couple of details such as dates and length of stay.
- **v3, static itineraries:** itineraries built from the most common questions, starting from a persona and a trip length. The town list grows to most coastal towns of tourism interest, useful bases and good stopping points, as the itineraries need them.
- **v4, AI planning guide:** agentic AI gathers what the traveler needs in conversation (in place of manual levers and filters) and plans from the knowledge base.
- **v5, user identity:** a traveler account to save a suggested itinerary, then edit, revise and refine it. Required for the MVP (Rick, 2026-12-15). Where it falls in the sequence is open question 12.
- **MVP beta:** opens the MVP to external users.

**After the MVP:**
- the Trip Pass and checkout
- the near-trip companion (reservation release reminders, weather swaps, cruise days, what is open)
- in-trip adaptation
- add-ons: the Acadia logistics module, the dog filter, a group and multi-generational mode, the audio drive, Inn Concierge (Summer Village Life is an early working example of this channel: a property app with an embedded guide)
- premium human service tiers for hard cases
- the New England clone (NH Seacoast, Massachusetts North Shore)
- a native app wrapper

## 7. Constraints

1. **About 20 hours a week** (Rick, brief section 15).
2. **Independent by design** (concepts report section 4, item 7):
   - no paid placement or featured listings
   - a published ranking method
   - affiliate links disclosed, shown after the verdict, and never changing a ranking
   - the right to say "skip"
3. **Every fact dated and sourced.** Subjective verdicts are labeled as Rick's call. Safety guidance (ledge trails, tides, weather) is taken from official sources word for word, and volatile facts say "confirm before you go" (concepts report section 9).
4. **No scraping.** Content comes from an approved source registry of public pages plus Rick's own knowledge, labeled as such. Never Facebook, Reddit, Google Places or review sites (concepts report section 2.4).
5. **Web first with an app option:** responsive web for desktop, phone and iPad, built so it can become a PWA or app later.
6. **Unlisted until the MVP beta.** Each stage is pushed to production for Rick to test and evaluate. The site is not promoted or shared with external users, but it is not locked down either: it is reachable by anyone with the URL, because it holds nothing sensitive (Rick, 2026-12-15).
7. **Built for what comes next:** the v1 schema carries the fields v2 to v5 need, and nothing in the engine is Maine-specific.
8. **Group towns at the level travelers think about them** and avoid getting too granular (Rick, 2026-12-15).
9. **Content must not sound AI-generated.** Every page follows the content voice and rules (section 5, item 11) (Rick, 2026-12-15).

## 8. Dependencies (brief section 7: boundaries and dependencies)

| We depend on | What we need from it | Risk if it changes or fails |
|---|---|---|
| Official sources: town sites, NPS (Acadia), the Maine Office of Tourism, state agencies | Citable, current facts on seasons, rules, parking and shuttles | Pages move or change without notice; facts go stale. Change detection and last-verified dates are the response. |
| Anthropic API (agentic AI drafting, the eval agent, later v4) | Model access at a modest cost | Price or model changes; a model update shifts draft quality. Pin model versions and re-run the evals after any change. |
| The Rocky Coast Labs shared platform (Fact, Rocky-Coast-Labs/ARCHITECTURE.md): one free-tier Supabase project with one schema per app, migrations kept in the Rocky-Coast-Labs repo, Vercel Hobby. A schema `rockycoast_core` is reserved for shared Rocky Coast Guide content and unused. The repo's Turborepo already holds the Rocky Coast Guide app family (`apps/summer-village`, live since 2026-08-23), with empty placeholder packages for shared core, auth and UI. | Storage, auth for admin editing (open question 5), production hosting, and a shared content schema that village apps can read | Documented gotchas: Supabase Auth accounts are project-wide across all apps; the free tier allows 2 active projects; `supabase config push` overwrites auth settings; a Vite SPA on Vercel needs a rewrite rule or deep links 404. Free tiers can pause: the Rock Music app's old standalone project was paused from inactivity (Fact, sonic-radius/CLAUDE.md). |
| GitHub (github.com/rallen7425) | The repo, created at the Plan gate | Low |
| Drive time data (needed in the v1 schema, used in v3) | Typical and peak drive times between towns and anchors | The data source's terms may limit storing or showing its results (open question 9) |
| Photos | Images for town and region pages | Rights. No scraped images: Rick's own photos, licensed images, or Creative Commons with attribution (open question 8). |

## 9. Assumptions (brief section 9)

| ID | Assumption | Why it matters | How to verify |
|---|---|---|---|
| **A1** | **Agentic AI can draft a town profile from approved sources that Rick approves with modest edits, at about 5 hours of his time per deep profile.** | **Swings the outcome most:** it sets v1's length and whether v3's town expansion fits in 20 hours a week. | Time the Ogunquit pilot end to end; track M6. |
| A2 | Every required field can be filled from public, citable sources or Rick's labeled knowledge, without scraping. | If not, fields stay empty or the no-scraping rule is under pressure. | Build the source registry for the pilot town and count the fields with no source. |
| A3 | The Rocky Coast Guide architecture already set up on the shared platform (an app in the Rocky-Coast-Labs Turborepo, shared regional content in `rockycoast_core`, Vercel) fits v1 at zero or near-zero cost. The studio uses two front-end stacks: Summer Village Life is a Vite and React single-page app; the Rock Music app is Next.js. A content site that will depend on search at the beta may need server-rendered pages. | Reuse saves Design and Build time and lets Summer Village Life read the same content. The wrong front end could hurt search later. | In Design: check the schema, admin auth and unlisted deployment against the platform, and test how a single-page app's town pages are indexed versus server-rendered ones. |
| A4 | A schema designed now can serve v2 to v5 without collecting content again. | Rework would cost weeks. | In Design, walk one persona match, one itinerary and one saved-then-edited itinerary through the schema on paper. |
| A5 | Grouped profiles (the Kennebunks, later the Yorks) match how travelers think, and village sub-entries keep the distinctions that matter. | Too coarse hides real differences; too fine multiplies the work. | Check how the real questions in set A name these places; test with B03 and C02. |
| A6 | Staying unlisted until the MVP beta costs little compared with launching v1 publicly. | A later launch means no search history, list or traffic signal before the beta. | Compare the expected beta date with the April to June planning rush (concepts report section 0). |
| A7 | About 12 personas cover most travelers well enough for v2. | Too few personas leave travelers with mixed constraints (a dog and a toddler) unserved until v4. | Map the parties stated in the 100 real questions to the draft personas. |
| A8 | Facts change slowly enough for one person to keep them current (Estimate: about 40 hours a year at full launch, concepts report section 2.4). | If facts change faster, freshness fails (M3). | Track the change rate of the pilot town's volatile facts for 60 days (concepts report open question 4). |
| A9 | Conversion to a paid pass at launch is 1.0% to 1.5% (concepts report section 2.5: the A5 base case and the skeptic's sensitivity). | Drives the sizing in section 11. | Fake-door test at the beta (concepts report open question 1). |
| A10 | A $10K peak month needs about 400 to 500 passes plus affiliate revenue (Estimate, concepts report section 0). | Drives the sizing in section 11. | Revisit once the pass price is tested. |

## 10. Hypotheses (brief section 10: root causes, separate from symptoms)

| # | Hypothesis | Evidence that confirms it | Evidence that kills it |
|---|---|---|---|
| **H1 (leading)** | **Travelers struggle because no source gives an independent, comparative verdict on which coastal towns fit them.** Information is plentiful, but it is promotional (tourism boards), revenue-driven (booking sites) or generic (AI chat). | Beta travelers pick a base or stop they had not named after reading profiles or persona matches; base-choice questions stay the largest cluster (set A: A001 to A007, A025 to A031). | Travelers say they already know where to go and only want logistics or booking. |
| H2 | Travelers lack a mental map of the coast, its regions and the distances between them, so they cannot place towns between their anchors. | "What's between Portland and Bar Harbor" questions are frequent (A011, B20); region pages are used heavily at the beta. | Travelers place towns easily and only ask about specific places. |
| H3 | General AI assistants get Maine specifics wrong, so travelers cannot trust them for planning. | The Bangor Daily News test in May 2026 found ChatGPT, Claude and Gemini making errors on Acadia (Fact, brief section 2); our own benchmark on set C repeats the result. | General assistants pass set C reliably. |

Symptoms these explain: overwhelm beyond a few high-profile towns, crowding at Bar Harbor, and doubt about news and local coverage (brief section 2).

## 11. Sizing (brief section 11)

**Market (Estimate, for the MVP and beyond; inputs tied to section 9):**
- **Core pool:** about 300K to 450K travel parties a year: out-of-state, first to third Maine trip, 3+ nights, more than one stop, June to mid-October (concepts report section 1, Estimate).
- **Passes needed for a $10K peak month:** 400 to 500 (A10).
- **Conversion:** 1.0% to 1.5% (A9).
- **Visitors needed in that month:**
  - 400 ÷ 0.015 = about 26.7K
  - 500 ÷ 0.010 = 50K

  So the range is **about 27K to 50K visitors in the peak month.**
- **As a share of the core pool, if each visitor were a separate party:**
  - 27K ÷ 450K = 6%
  - 50K ÷ 300K = 17%

  Visitors are not parties (one party often has several visitors) and some come from outside the core pool, so the true share is lower. Even so, **reach is the swing factor, not product scope.**

**Effort for v1 (Estimate, Rick's hours):**

| Work | Hours |
|---|---|
| Design: schema, both templates, knowledge base strategy, site and admin structure | 15 to 25 |
| Design: content voice and rules (voice guide, banned patterns, checks) | 4 to 6 |
| Content: 8 town profiles at about 5 to 7 hours each (A1) | 40 to 56 |
| Content: state and 5 region pages | 8 to 12 |
| Content: points of interest, about 8 to 10 per town at about 20 minutes each | 20 to 28 |
| Build: pipeline (source registry, agentic AI drafting, review queue, provenance) | 25 to 40 |
| Build: admin site | 20 to 30 |
| Build: public site (desktop, phone, iPad) | 25 to 35 |
| Build: eval harness | 10 to 15 |
| **Total** | **about 170 to 245 hours** |

At 20 hours a week that is about 9 to 12 weeks after this intent is accepted, which puts v1 around March 2027. The Ogunquit pilot will replace these estimates with real numbers.

## 12. Constraints and risks (brief section 13)

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | Content takes longer per town than estimated (A1) | Medium | High | Pilot one town first; time-box each profile; cut town depth before cutting sourcing |
| R2 | Staying unlisted until all five MVP stages are done means the beta misses the 2027 planning rush, with no search, list or traffic signal until late 2027 or 2028 (A6) | High | Medium | Accept it knowingly, or add a holding page with email sign-up (open question 6) |
| R3 | Agentic AI drafts contain invented or outdated facts that reach the knowledge base | Medium | High | Source and date on every fact; nothing publishes without Rick's approval; the trap set (C) runs on every build |
| R4 | The schema needs rework when v2 to v5 arrive (A4) | Medium | Medium | Walk v2, v3 and a saved itinerary through the schema on paper in Design |
| R5 | Photo rights | Medium | Medium | Own, licensed or Creative Commons images with attribution; no scraping |
| R6 | A free tier pauses or limits the production site | Medium | Low | Keep-alive or a paid tier before the beta |
| R7 | Grouping hides distinctions travelers care about (A5) | Low | Medium | Village sub-entries; the open question on region drill-in |
| R8 | Scope grows inside a stage as new ideas arrive | Medium | Medium | One intent per change; new ideas go to section 6 |
| R9 | Rick's available hours drop below 20 a week | Medium | High | Fewer towns per stage; the stage order holds; dates slip rather than quality (concepts report section 8) |
| R10 | Safety or liability exposure from wrong guidance | Low in v1 (unlisted) | High at the beta | Official sources word for word; "confirm before you go"; LLC and terms before the beta (concepts report section 9) |
| R11 | Content reads as AI-generated, which undercuts the named local voice and trust | High without controls | High | Content voice and rules (section 5, item 11); M7 on every page; Rick's read-through |
| R12 | Someone finds the unlisted URL before the beta (a shared link, or a search engine indexes it) | Medium | Low | Nothing sensitive on the site; ask search engines not to index it until the beta (open question 5) |
| R13 | User accounts bring personal data into the product (email, trip dates, party details such as kids' ages), with privacy and security duties before the beta | Certain once v5 ships | Medium | Collect the minimum; a privacy policy and data deletion before the beta; flagged for Rick as policy owner in the v5 spec |

## 13. Open questions (ordered by how much the answer changes the plan)

| # | Question | Who answers | When |
|---|---|---|---|
| 1 | Depth for the four towns outside Southern Maine (Portland, Boothbay Harbor, Camden, Bar Harbor): full deep guide, or standard guide with the full set of persona and itinerary fields? Proposal: standard guide, full fields. | Rick | Before Design |
| 2 | How far to group towns, and whether to present them as a region with the option to drill in to towns and villages | Rick, in Design | Design |
| 3 | Which point-of-interest types come in v1 (beaches, attractions, parks, lighthouses, lodging). Lodging touches the independence and affiliate rules. | Rick, in Design | Design |
| 4 | Stack: build on the shared platform with content in `rockycoast_core` (A3)? Which front end: a single-page app as in Summer Village Life, or server-rendered pages for search? | Rick as tech lead, in Design | Design |
| 5 | Two details for the unlisted site. First, whether search engines are asked not to index it until the beta. Second, how editing in the admin site is protected, since anyone with its URL could otherwise change content (the public site itself needs no protection). | Rick, in Design | Design |
| 6 | A holding page with email sign-up before the beta (R2)? It would be a first external touchpoint. | Rick | Before Build |
| 7 | When the Trip Pass and revenue arrive: at the beta (v4) or later? | Rick | v4 intent |
| 8 | Photo sources and rights | Rick, in Design | Design |
| 9 | Drive time data source and its terms of use | Design | Design |
| 10 | Product name and domain. "Rocky Coast Guide" is already the name of the guide section in Summer Village Life and of its company line (Rocky-Coast-Guides/CLAUDE.md); "Coast Guide" is this project's working title. | Rick | Before the beta |
| 11 | The persona set: how many and which. Needed for v2, but the schema needs to know the persona-fit fields now. | Rick | Design (fields); v2 intent (personas) |
| 12 | Where user identity falls in the MVP sequence: with v3 (save a static itinerary), with v4 (save and refine with the AI guide), or as its own stage after v4. Also the sign-in method. | Rick | v3 intent |

**Carried from the concepts report (section 11), by name:**
- Real conversion and price by age band (fake-door test): at the beta
- Facebook group admins' rules: before the beta
- Search demand for the answer-page queries (Keyword Planner): before the beta
- Fact change rate: starts with the v1 pilot (A8)
- Host-agency commission for Maine inns: after the MVP
- Recreation.gov terms for alert services: with the Acadia module
- Maine Office of Tourism data for the true shoulder months: v3

## 14. Decisions (Plan stage)

- **2026-12-15, D1 (Rick):** intent v1 is a content-focused web site for desktop, phone and iPad: the state, a breakdown of the regions, and a town-by-town guide for the priority towns, on an underlying content system and knowledge base. Step 2 is static itineraries from the most common questions; step 3 is an AI planning guide. This replaces the I1 to I6 sequence in research/intent-candidates.md. The direction in brief section 15 is unchanged.
- **2026-12-15, D1b (Rick):** v1 is town profiles only. Persona matching (personas matched to towns) comes as a stage, with a persona grid as a Design input. Gathering what the traveler needs should use agentic AI rather than manual levers and filters. Added an admin site for reviewing and evaluating content. User identity (save, edit, revise and refine an itinerary) is a later stage.
- **2026-12-15, rejected (Rick):** manual filters and static side-by-side comparisons in v1 (option 2). Reason: throwaway work; effort goes to the final approach instead.
- **2026-12-15, rejected (Rick):** Town Match with a traveler form in v1, and the combined I1 plus minimal I2. Reason: build the content and infrastructure first, then add matching and itineraries as stages.
- **2026-12-15, D1c (Rick):** the work is sequenced. v1 is content only (town profiles) on infrastructure built to support town matching and static itineraries, which are added in later stages.
- **2026-12-15, D1d (Rick):** the MVP is all four stages (content, persona matching, static itineraries, AI planning guide). It stays private until the MVP is ready for a beta. Each stage is pushed to production for Rick to test and evaluate, with no external users.
- **2026-12-15, D2 (Rick):** towns for v1 and v2 are Ogunquit, Wells, the Kennebunks, Old Orchard Beach, Portland, Boothbay Harbor, Camden and Bar Harbor. From v3, the list grows to most coastal towns of tourism interest, useful bases and good stopping points, as itineraries need them.
- **2026-12-15, D2 grouping (Rick):** Kennebunk, Kennebunkport and Cape Porpoise are one profile; the Yorks are one profile when they come in. Group towns into logical groups and avoid getting too granular. Whether to present groups as a region with drill-in is open (question 2).
- **2026-12-15, D2 (Rick):** Biddeford and Saco are low priority and wait for the content expansion. Attractions that do not need a town page (beaches, Funtown Splashtown USA in Saco, a convenient hotel) become points of interest.
- **2026-12-15, rejected (Rick):** all 8 Southern Maine towns at depth as the v1 list (Claude's recommendation). Reason: Rick chose Southern Maine plus the anchors that travelers plan around elsewhere on the coast.
- **2026-12-15, review of v0.1 (Rick):** "private" means unlisted. The site is reachable by anyone with the URL and is not locked down or protected, because it holds nothing sensitive. Restricted access was removed from scope.
- **2026-12-15 (Rick):** an existing repo, github.com/rallen7425/Rocky-Coast-Guides, was used for the Summer Village Life prototype, which is closely aligned and was meant to include a Rocky Coast Guide section for the area. Where this project's repo lives is settled at the Plan gate.
- **2026-12-15, repo (Rick):** repurpose github.com/rallen7425/Rocky-Coast-Guides as this project's repo. At the Plan gate, the current Summer Village Life code is tagged to keep the fallback, then the playbook layout goes at the root. Database migrations still go in Rocky-Coast-Labs under the studio convention. Rejected: building in the Rocky-Coast-Labs monorepo now (the playbook layout would sit a level down among unrelated apps; shared code waits for a second village app, per ARCHITECTURE.md) and a new empty repo.
- **2026-12-15, review of v0.2 (Rick):** the MVP requires user identity: save a suggested itinerary, then edit, revise and refine it. This moves identity from after the MVP to inside it (v5), superseding that part of D1b and D1d.
- **2026-12-15, review of v0.1 (Rick):** added content voice and rules to the town content profile and the schema: a content tone and writing rules, plus steps to make sure content does not sound AI-generated.

## 15. Revision notes

- 0.1 (2026-12-15): first draft from the Plan decisions on 2026-12-15. Status Draft, awaiting Rick's review.
- 0.2 (2026-12-15): Rick's review changes. The site is unlisted rather than access-controlled (sections 2, 5, 7, 8, 12 and 13). Added content voice and rules as scope item 11, constraint 9, measure M7, risk R11 and 4 to 6 hours of Design effort. Added risk R12. Open question 5 now covers search indexing and admin edit protection. Status still Draft.
- 0.3 (2026-12-15): Rick's review change. User identity and saved itineraries are now part of the MVP as v5 (sections 2, 4, 5, 6, 7, 9 and 12). The schema carries stable IDs for saved itineraries. Added risk R13 and open question 12. No change to v1 effort. Status still Draft.
- 0.4 (2026-12-15): Added what the existing Rocky Coast Guide work means for v1, from Rocky-Coast-Guides/CLAUDE.md and Rocky-Coast-Labs/ARCHITECTURE.md: Summer Village Life as a consumer (section 4), the shared platform and its gotchas (section 8), A3 rewritten, open questions 4 and 10 updated, Inn Concierge note (section 6). Status still Draft.
- 0.5 (2026-12-15): Logged the repo decision (section 14). Status still Draft.
- 1.0 (2026-12-15): Accepted by Rick at the Plan gate. Status set to Accepted.
