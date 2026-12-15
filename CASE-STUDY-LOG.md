# Rocky Coast Travel Planner case study log

Purpose: a running, high-level record kept so a 1 to 2 page case study can be written at the end for Rick's website or blog.
How it is kept: Claude adds an entry at each milestone (stage gate, pivot, notable decision or lesson). Entries stay short: what happened, why it mattered, evidence. Rick can edit freely.

## Project snapshot
- Product: an independent Maine coast guide (web site) with an automated trip planner and a near-trip and in-trip companion (app), plus "Town Match" (working title "Coast Guide").
- Builder: Rick Allen, Rocky Coast Labs (solo), working with agentic AI (Claude) as analyst, designer and SDLC coach.
- Why it exists: "Travelers to Maine struggle to figure out where to go on their Maine vacation." (Rick, brief.md)
- Method: AI-native SDLC (Frame, Plan, Design, Build, Test, Deploy, Maintain), adapted for a solo builder.
- Status: Stage 2, Design (next). Plan gate passed 2026-12-15; repo set up the same day.

## Timeline
| Date | Stage | What happened | Why it mattered | Evidence |
|---|---|---|---|---|
| 2026-08 | Pre-frame | Concept explored: a dynamic, context-aware alternative to static guidebooks, with Plan mode and Here mode, and agentic AI as curator of vetted content rather than a live content generator | Set the product thesis and the trust stance on AI | Earlier chats |
| 2026-10-20 | Pre-frame | Problem brief drafted; lead segment set to empty nesters and retirees, families moved out of scope for the prototype | First written problem statement; audience narrowed | brief.md |
| 2026-12-13 | 0. Frame | Kickoff under the Rocky Coast Labs playbook: SDLC.md and this log created, framing interview started | Project now runs through explicit stages and gates | SDLC.md |
| 2026-12-13 | 0. Frame | Geography set: MVP covers the whole Maine coast plus NH Seacoast and Mass North Shore; prototype covers Ogunquit, Wells, Kennebunkport | Resolved a conflict between the Aug concept and the Oct brief; keeps the MVP useful and the prototype small | brief.md section 15 |
| 2026-12-13 | 0. Frame | Social research added (100 questions from about 1,100 Facebook posts and 60 web pages), checked against Maine Office of Tourism visitor data; persona draft written | Personas rest on two independent sources | research/ |
| 2026-12-13 | 0. Frame | Critique pass on the social research: fact-checked against NPS and official sources, cross-checked with Reddit, TripAdvisor, Fodor's, Cruise Critic and RV forums | Clusters and Acadia facts held up; found the prototype region nearly missing from the research, untraced summary examples, and low AI trust among 50+ travelers | research/critique-top-100-questions-2026-12-13.md |
| 2026-12-13 | 0. Frame | Rick challenged the shoulder-season 55+ lead persona; persona ranking reopened | The builder overruled the AI's draft with a sharper business lens; the research was re-aimed at his hypotheses | brief.md section 15 |
| 2026-12-13 | 0. Frame | Research swarm: five specialist agents (personas, Maine travel agent, industry analyst, content strategist, monetization consultant) from one shared briefing, then synthesis, an independent skeptic review and a final review | A day's work produced a sourced audience, eight scored concepts and a phased plan; the skeptic changed the recommendation | research/concepts-report-2026-12-13.md, research/swarm/ |
| 2026-12-13 | 0. Frame | Recommendation shifted after the skeptic review: from an app-first trip pass to "service first, software second" | Needed fewer buyers on paper; reframed the moat as name, list and trust | concepts report v2, sections 5, 7 and 10 |
| 2026-12-13 | 0. Frame | Rick reframed $10K a month as a peak-month aspiration, not pass/fail, and positioned the product as the unbiased alternative to promotional tourism sites | Turned kill gates into learning checkpoints; made independence a design rule | concepts report v2.1 |
| 2026-12-13 | 0. Frame | Rick chose the direction: an independent coast guide with an automated trip planner and companion; rejected a $149+ planning service; chose whole-coast routes with Southern Maine in depth; added "Town Match" | The builder's judgment on willingness to pay and on the anchor-led traveler overruled the AI's service-first recommendation; Town Match turned the biggest question cluster (where to base) into the signature feature | concepts report v2.3, section 0 |
| 2026-12-13 | 0. Frame | Brief rewritten in Rick's voice (context, customers, scope, out of scope); broad audience across all three segments; web site plus app; 20 hours a week | The brief now reflects the chosen direction and the builder's real capacity | brief.md |
| 2026-12-13 | **Frame gate** | Rick accepted the brief | First stage gate passed, the same day the playbook kickoff began | brief.md, SDLC.md |
| 2026-12-13 | 1. Plan (prep) | Plan-prep research: an eval question set (100 real, 40 gap, 12 trap questions with grading criteria), a 54-town list by region, tier and depth, and intent candidates recommending "Coast Guide and Town Match" first | Gives the intent testable success measures and a defined content scope | research/eval-questions.md, research/town-list.md, research/intent-candidates.md |
| 2026-12-13 | 1. Plan (prep) | Rick kept the stages clean: the Town Profile template moved to Design and writing the profiles to Build, mid-task | The builder held the AI to its own playbook when it started drifting into later-stage work | SDLC.md, design-inputs/ |
| 2026-12-15 | 1. Plan | Rick reshaped the first intent. Both of Claude's options were feature-shaped (a free guide with Town Match, or that plus a planner). Rick made v1 a content foundation instead: schema, knowledge base, admin review site and 8 town profiles, staged toward persona matching, static itineraries and an AI planning guide, all private until an MVP beta. He modeled the content process on his Rock Music app. | Infrastructure-first sequencing reuses a pattern proven elsewhere in the studio and avoids throwaway filter work; the trade-off (no public signal before the 2027 planning rush) is logged as a risk | intent/v1/intent.md (Draft v0.1), sections 5, 12, 14 |
| 2026-12-15 | 1. Plan | Rick's review of the draft: "private" means unlisted, not locked down; content voice and rules added so content does not sound AI-generated; user identity (save and refine an itinerary) moved inside the MVP as v5 | Each change came from the builder reading the draft against how he wants the product to feel and be tested | intent/v1/intent.md v0.2 to v0.3 |
| 2026-12-15 | 1. Plan | Rick pointed to existing studio work: the Rocky-Coast-Guides repo (Summer Village Life prototype, which embeds a "Rocky Coast Guide" section) and the Rocky-Coast-Labs shared platform, which already reserves a schema for shared regional content. He chose to repurpose Rocky-Coast-Guides as this project's repo. | The project joins an app family the studio had already planned for, so village apps can read the same knowledge base | intent/v1/intent.md v0.4 to v0.5, sections 4, 8 and 14 |
| 2026-12-15 | **Plan gate** | Rick accepted intent v1. Claude tagged the old Summer Village Life state (`summer-village-life-final`), moved it to archive/, laid out the playbook structure and made the first commit | Second stage gate passed; the repo now holds the brief, the research and the accepted intent | intent/v1/intent.md v1.0, this repo's first playbook commit |

## Key decisions and pivots
- Lead segment: empty nesters and retirees first (brief.md, 2026-10-20). Replaced 2026-12-13 by a broad audience across families, couples and empty nesters.
- Geography: whole-coast routes, Southern Maine in depth first (2026-12-13).
- $10K a month is an aspiration for a peak month (2026-12-13).
- Positioning: independent and unbiased (2026-12-13).
- Direction: coast guide plus automated planner and companion plus Town Match; services later, for hard cases only (2026-12-13).
- MVP staged as content foundation, persona matching, static itineraries, AI planning guide; private until beta; manual filters rejected as throwaway (2026-12-15).
- v1 towns: Southern Maine core plus the coast's anchors (Portland, Boothbay Harbor, Camden, Bar Harbor), grouped at the level travelers think (2026-12-15).
- User identity is part of the MVP (v5); the site is unlisted, not locked down; content voice and rules are in v1 (2026-12-15).
- Repo: repurposed Rocky-Coast-Guides rather than a new repo or the monorepo (2026-12-15).

## Lessons so far
- Social listening shows what people ask, not who is asking: 78 of 100 questions never said who was traveling, and the search keywords favored families. Pair it with survey data before ranking personas.
- Match the research channel to the persona: Facebook reaches travelers 55+, Reddit reaches younger ones. Choose channels deliberately.
- Research has to cover the place you will build first: about half the questions were about Acadia, while the prototype is the South Coast.
- An independent skeptic is worth the cost: it caught a misread headline, an impossible launch date, understated founder hours and scoring that favored the recommendation.
- Define the success metric once, up front, and make sure it is the builder's definition: "$10K a month" meant three different things across agent outputs, and Rick's own meaning (a peak-month aspiration) differed from all of them.
- The AI optimizes what it is told to optimize. The skeptic's revenue math pushed toward a high-ticket service; the builder's judgment about what travelers will actually pay, and about the traveler who only knows one anchor, produced a better direction.
- Stage discipline cuts both ways: the coach is supposed to enforce gates, but the builder caught the coach starting Design and Build work during Plan.
- Options framed by the AI tend to be feature slices. The builder's instinct was to sequence by capability (content system first) and to reuse a pipeline from another studio project, which the research had not considered.
- Check what the studio already has before planning infrastructure. The shared platform and an earlier prototype already covered part of this project's plan, and the research had not looked at either.

## Metrics to report at the end
- Time from first conversation to accepted brief: same day as the playbook kickoff (2026-12-13); the concept dates to Aug 2026
- Time from first conversation to accepted intent: 2 days from the playbook kickoff (2026-12-13 to 2026-12-15); five draft revisions in one session
- Time from accepted intent to accepted spec:
- Design iterations:
- First version build time:
- Success measures from the intent: M1 to M7 (intent/v1/intent.md section 3)

## End-of-project summary outline (1 to 2 pages)
1. The problem, in one paragraph (Rick's words).
2. Why existing options didn't fit.
3. The approach: AI-native SDLC with agentic AI as analyst, designer and coach.
4. Three or four turning points from the timeline.
5. What shipped and what was deliberately left out.
6. Results: the metrics above.
7. Lessons for other builders.
8. What's next.

Before publishing: Rick decides how much personal context to include.
