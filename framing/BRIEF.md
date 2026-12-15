# Problem Brief

> How to use this file: copy it into the repo folder before the call. Fill the sections tagged [YOU] live during step 1, in your own words, rough is fine. Sections tagged [CLAUDE] get populated through the Q&A and critique steps. Never put an assumption under "What we know". This file is shared with ChatGPT, so keep instructions to AI tools out of it.

---

## 1. Problem statement [YOU]
> Travelers to Maine struggle to figure out where to go on their Maine vacation. Most fly into either Boston or Portland and plan to drive to Bar Harbor, but want to stop in interesting coastal towns along the way.

## 2. Context [YOU]
> Maine is a popular travel destination. People love the beautiful coast, seafood, and quaint villages. After growing up in Bar Harbor and summering in Wells, I have experienced it first hand. However, as a member of a number of social media groups, I have observed several patterns and challenges that travelers face
>
> * Most travelers drive (78% of visitors drove to Maine in 2024, per the Maine Office of Tourism), whether driving from their home or flying to Boston or Portland and renting a car. They expect to drive along the coast and visit many towns, staying overnight in a few. Beyond a few high profile towns, travelers are overwhelmed by where to go.
> * Many people plan Bar Harbor as their final destination and struggle with where to stay along the way and where to stop.
> * Some towns, like Bar Harbor, have a bad reputation in recent years for crowds causing many people to seek out alternate locations.
> * TV and movies have created an idealized view of coastal Maine as friendly small towns and people are searching for their own undiscovered quaint towns. However, these are rare, as many alternate locations are hard to get to, lack hospitality services, or may be very small with little to see and do.
> * Many people see news reports on locations and want to evaluate whether they are worth the time, while much of the coverage comes from tourist boards or local residents, so the information is biased.
>
> Available sources for planning are inadequate. As a primarily rural state there is a lack of dedicated sites/apps like with larger cities such as Boston or New York. Typical travel sites are geared toward hotel revenue from bookings. Others are geared towards specific activities, in particular sites for hiking. AI is filling this gap with apps like ChatGPT and Claude, but the open ended generic information is unreliable and designed to serve every use case, not optimized for travel. Everything apps like ChatGPT, Claude, and Gemini are great tools for research, but they are not optimized for an audience that is already overwhelmed and struggling with the mass of content available, with a range of biases. They also get Maine specifics wrong: in a May 2026 Bangor Daily News test, ChatGPT, Claude, and Gemini made errors on Acadia's reservation rules, trail details, and shuttle information. None of these are focused on maximizing the trip while traveling.
>
> Travelers need a better source for planning.

## 3. Customers and users [YOU]
> This is a consumer app, so Users are the Customers. The target audiences are 1) Families, 2) young couples with no kids, and 3) empty nesters and retirees. We will focus broadly on all 3 segments as they have similar needs and vary more based on the specific needs and interests. The biggest opportunity is around summer vacation planning, but fall and shoulder season are still needs.

## 4. Consumers of the capability [CLAUDE]
> Template: Every team or system that depends on this capability working, and what each needs from it. One line each. Plain-language test: "Who and what breaks, or gets a worse day, when this fails?"

## 5. Scope (in scope) [YOU]
>We are creating an AI powered mobile app with a corresponding web site, focused on the following:
>	- Trip planning guidance, helping the user plan where to go on vacation, based on interests, time, preferences, and travel style.
>	- Destination information to help travelers finalize their plans and plan what to do when at the destination.
>	- Address common questions.
>	- Town profiles and Town Match, matching towns to the traveler, family or group to suggest where to base and alternatives to crowded or expensive anchors.
>	- An automated trip planner: an interactive form, templates and AI build a realistic route from the traveler's anchors, with no manual step.
>	- A companion for the days before and during the trip, adapting to weather, feedback, timing changes and new events.
>	- Whole-coast routes, with Southern Maine in depth first, built so it can extend to other New England markets.
>	- The web site hosts the free guide content (town profiles, comparisons, alternatives, what's on) and is how most travelers will first find us.

## 6. Out of scope [YOU]
> This is not a travel site that favors booking travel over helping plan and provide guidance. No paid placement or featured listings. We will not compete with local guides, such as restaurant guides targeted at local residents. Not a single-destination guide.

## 7. Boundaries and dependencies [CLAUDE]
> Template: Systems and teams we touch but do not own (for example barcode, ticket lifecycle, entry, accounts). For each: what we need from it and the risk if it changes or fails.

## 8. What we know [YOU]
> Travelers plan their trips around several high profile destinations, Boston (travel hub and largest regional airport), Portland (the largest city in Maine), and Bar Harbor and Acadia National Park (the highest profile and best known destination in the area). Travelers struggle to know where to go from other small coastal towns, beach destinations, foodie locations.

## 9. Assumptions [CLAUDE]
> Template: Numbered A1, A2... Each line: the assumption, why it matters (what changes if it is wrong), and how we would verify it. Flag the one assumption that swings the outcome most.

## 10. Hypotheses [CLAUDE]
> Template: Suspected root causes, kept separate from symptoms. For each: the hypothesis, the evidence that would confirm it, the evidence that would kill it. Mark the current leading hypothesis.

## 11. Sizing [CLAUDE]
> Template: Back-of-envelope funnel and range, with every input tied to an assumption ID from section 9. Show the arithmetic. State the result as a range, not a point.

## 12. Success metrics [CLAUDE]
> Template: 2-3 metrics. For each: name, numerator, denominator, time window, and target if known. Include at least one reliability or latency metric and one downstream signal (for example support contacts).

## 13. Constraints and risks [CLAUDE]
> Template: Limits on our options (time, technical, regulatory, scale, fraud and abuse) and the top risks. For each risk: likelihood, impact, and a one-line mitigation.

## 14. Open questions [CLAUDE]
> Template: Unanswered questions, each with who could answer it (interviewer, engineering, data, client). Order by how much the answer would change the plan.

## 15. Decisions made [CLAUDE]
> Template: One line per decision: step or time, decision, reason. Also log rejected suggestions with the reason, so the trail shows judgment and not just acceptance.

- 2026-10-20, brief draft: Lead segment is empty nesters and retirees; families are out of scope for the prototype. Reason (Rick): off-season travel and more time to plan; families are limited to summer. Supersedes the Aug 2026 families-first concept. **Superseded 2026-12-13 (see section 3 decision below).**
- 2026-12-13, Frame Q1: MVP geography is the entire Maine coast, in five segments (Southern Maine coast; Portland, Casco Bay and surroundings; MidCoast; Bar Harbor and Acadia; DownEast), plus the adjacent New Hampshire Seacoast and Massachusetts North Shore. Reason (Rick): travelers weigh all of these options, so narrowing would limit the app's usefulness.
- 2026-12-13, Frame Q1: Prototype geography is the Maine South Coast (Ogunquit, Wells, Kennebunkport). Reason (Rick): simplicity and focus.
- 2026-12-13, rejected: Southern Maine only (Kittery to Portland) as the MVP region, from the Aug 2026 concept, and Portland to Camden/Rockland as a middle option. Reason: both cut out regions travelers compare when planning.
- 2026-12-13, Frame: the shoulder-season 55+ persona ranking in research/personas.md was reopened. Reason (Rick): shoulder trips may be shorter, a season-specific product is weaker, and older adults are a weak target for a paid AI app. That draft is superseded by research/concepts-report-2026-12-13.md.
- 2026-12-13, Frame, scoping for the research report (Rick): no revenue model is off limits if legal and ethical; the product need not be a downloaded app, but an app or web with an app option is part of every concept; ramp to $10K a month in 6 months ideal, 12 acceptable; expansion within New England only.
- 2026-12-13, Frame (Rick): $10K a month is an aspiration for a peak month, not a pass/fail metric. Decisions favor what moves the business toward a $10K peak month, not whether a model predicts it. Replaced the report's staged goal and kill gates with learning checkpoints (report v2.1).
- 2026-12-13, Frame (Rick): VisitMaine.com and similar tourism board sites are promotional and do not offer critical assessment; they are not the main competitive threat, and their limits create the opening for an unbiased source. Added "independent by design" to the shared foundation (report v2.1, section 4).
- 2026-12-13, Frame (Rick): direction chosen. An independent Maine coast guide (free) with an adaptive, automated trip companion (paid per trip) that starts from the traveler's anchors and adapts to weather, feedback, dwell time and new events. Other concepts become add-ons: the Acadia logistics module, the dog filter, a group and multi-generational mode, the audio drive, Inn Concierge. Report v2.2, section 0.
- 2026-12-13, Frame (Rick): first paid version covers whole-coast routes with Southern Maine in depth (option 2b), not a single destination. Reason: the opportunity is a full coast guide.
- 2026-12-13, Frame (Rick): added Town Match, town profiles matched to a traveler, family or group profile (like a dating profile), to answer "which town should we base in" and suggest alternatives. Signature feature of the guide and the base-choice step.
- 2026-12-13, Frame (Rick): the core is C2 (the guide) + a fully automated C5 (the trip planner) + C3 (the near-trip and in-trip companion). C5 uses an interactive form, templates and agentic AI with no required human step. Reason: a manual service is dated, does not scale and would not extend to other markets. Rick's judgment goes into the content graph, not into reviewing each plan. Report v2.3, section 0.
- 2026-12-13, Frame (Rick): section 2 (Context) written. Kept as stated after review: "none of these are focused on maximizing the trip while traveling" (Google Maps and single-location Acadia apps are not trip-optimized planning tools; other small apps are not credible threats) and "a lack of dedicated sites/apps" (meaning dedicated city-style apps; magazines such as Down East are not travel apps). Added the 78% drive statistic and the Bangor Daily News AI accuracy test.
- 2026-12-13, Frame (Rick): section 3 (Customers) rewritten. Broad focus on all three segments (families, couples without kids, empty nesters and retirees) because their needs are similar and vary more with specific needs and interests than with life stage. Summer vacation planning is the biggest opportunity; fall and shoulder seasons are still served. Removed the empty nesters and retirees first focus, which was written for a fall release. Resolves the pending core audience decision.
- 2026-12-13, Frame (Rick): section 6 (Out of scope) rewritten. Removed "the prototype will not focus on families", which conflicted with section 3. Added: no paid placement or featured listings; not a single-destination guide.
- 2026-12-13, Frame (Rick): section 5 (Scope) updated. Added a corresponding web site alongside the app, plus Town Match, the automated planner, the near-trip and in-trip companion, and whole-coast routes with Southern Maine in depth. Rick's original three bullets kept.
- 2026-12-13, Frame (Rick): planning assumption of about 20 hours a week. Implication: v1 is scoped tightly, and the $10K peak-month aspiration is more likely in summer 2028 than 2027 (report section 8).
- 2026-12-13, cut (Rick): the optional media partnership. No partnership is planned.
- 2026-12-13, rejected (Rick): a paid planning service at $149+ as the starting point (the skeptic's "Trip Desk"). Reason: few travelers pay a substantial planning fee unless the trip is unusually hard (large or special-needs groups, special occasions, proven savings, luxury). Service tiers stay as later north stars.
- 2026-12-13, rejected (Rick): Plan Check as a standalone product. Reason: it assumes travelers already have a first draft, while the core problem is travelers with one anchor who do not know where else to go. The realism check becomes a mechanic inside the companion.

## 16. Critique log [CLAUDE]
> Template: A record of each review pass (persona critique, ChatGPT review). For each finding: source, finding, accepted or rejected, and the section it changed. Changes made from a critique are marked [critique] or [chatgpt] in the section itself.

- 2026-12-13, critique of the social question research (research/critique-top-100-questions-2026-12-13.md). Clusters and Acadia facts confirmed; traceability gaps and thin Southern Maine coverage found. No brief sections changed.
- 2026-12-13, independent skeptic review of the concepts report draft v1 (research/swarm/skeptic-review.md). 14 findings plus one missed concept; all accepted, two adjusted. Full log in research/concepts-report-2026-12-13.md, section 10. The skeptic's service-first recommendation (Trip Desk) was later rejected by Rick (see section 15).
- 2026-12-13, Claude review of section 2 (Context): five typo fixes accepted; the 78% drive statistic and the Bangor Daily News test accepted; suggestions to soften "none ... focused on maximizing the trip" and "lack of dedicated sites/apps" rejected by Rick, with reasons in section 15; a suggested line on Southern Maine coverage not taken up.
- 2026-12-13, Claude review of section 6 (Out of scope): flagged the conflict with section 3; suggested replacement accepted by Rick.
