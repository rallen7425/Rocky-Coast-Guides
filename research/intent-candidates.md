# Intent candidates: what to plan first

- **Status:** Accepted by Rick as a Plan input (2026-12-13). The choice of first intent (I1 alone or I1 plus a minimal I2) is made when intent.md is drafted.
- **Inputs:**
  - brief.md (accepted)
  - research/concepts-report-2026-12-13.md, section 0 (direction) and section 11 (Plan inputs)
  - research/eval-questions.md
  - research/town-list.md
- **Constraint:** about 20 hours a week. The playbook keeps intents small: one intent per change, with later changes named as future intents.

## Candidate intents

| # | Intent (working name) | What it delivers | Free or paid | Depends on | Size (Estimate, at 20 h/week) |
|---|---|---|---|---|---|
| I1 | **Coast Guide and Town Match** | Web site with town profiles (Southern Maine deep, the rest of the coast standard or thin); Town Match from a short traveler form; side-by-side town comparisons; "instead of X" alternatives; email sign-up | Free | Content pipeline (minimal), eval harness | 8 to 12 weeks after the spec |
| I2 | **Trip Planner** | Interactive form (anchors, dates, party, pace, budget, priorities); automated route with bases, nights and alternatives; built-in realism check; weather Plan B; Trip Pass checkout | Paid | I1 content and Town Match | 6 to 10 weeks |
| I3 | **Near-trip companion** | Reservation release reminders, 5-day weather swaps, cruise days, what's open, what's on | Part of the pass | I2, events feed | 4 to 6 weeks |
| I4 | **In-trip adaptation** | Feedback ("the kids didn't like X"), changes to time in each place, location-aware picks, new events | Part of the pass | I2, I3 | 6 to 10 weeks |
| I5 | **Add-ons** | Acadia logistics module, dog filter, group and multi-generational mode, audio drive, Inn Concierge | Mixed | I2 to I4 | Each its own intent |
| I6 | **New market clone** | NH Seacoast or North Shore on the same engine | Mixed | All of the above | Later |

Two pieces of capability sit underneath every intent rather than standing alone. I'd fold the minimal version of each into I1:
- **Content pipeline:** source registry, ingest, change detection, review queue.
- **Eval harness:** the question set run against each build.

## Recommendation: intent v1 is I1, Coast Guide and Town Match

**Why first:**
1. **It attacks the biggest risk.** Getting customers is the main risk (concepts report, section 0). Free town pages, comparisons and Town Match answer the searches travelers already make ("Bar Harbor or Southwest Harbor?", "where to stay instead of Bar Harbor"). They are also what assistants cite and what people share in groups. I1 tests whether people come before paid features are built.
2. **It builds what everything else needs.** The planner, companion and add-ons all run on the town profiles and the content graph. Building the planner first would mean building that content anyway, without a way to learn from traffic.
3. **It uses the signature idea and Rick's strongest edge.** Town Match plus deep Southern Maine coverage is distinctive, and Rick can check it himself.
4. **It can ship before the planning season.** Summer trips are planned about 2 months ahead, so April to June is the rush. I1 live by late March or April keeps that window open. I2 can follow by June.
5. **It fits 20 hours a week.**

**The trade-off:** I1 earns little money on its own, through lodging affiliate links at the base-choice step and the email list. Paid revenue starts with I2. If earning in summer 2027 matters more than learning, the alternative is a combined v1 (I1 plus a minimal I2). That is larger and puts the April launch at risk.

**Proposed sequence (Estimate):**

| Intent | Plan and Design | Build and test | Live |
|---|---|---|---|
| I1 Coast Guide and Town Match | late Dec to Jan | Feb to Mar | Late Mar or Apr 2027 |
| I2 Trip Planner | Mar | Apr to May | Jun 2027 |
| I3 Near-trip companion | May | Jun | Jul 2027 |
| I4 In-trip adaptation | After the summer, using real feedback | Winter | Spring 2028 |

## What intent v1 would contain (outline for the Plan stage)
- **Problem:** Rick's words from the brief.
- **Outcome:** a traveler who knows one or two anchors can find where to base and where else to go, with honest, dated reasons, in a few minutes.
- **Success measures** (the product works for the user):
  - Town Match answers to the base-choice questions in the eval set (A001 to A007, A025 to A031, B01 to B18) pass the grading criteria at the release bar.
  - Share of Town Match users who open an alternative they had not named.
  - Email sign-ups per 100 visitors.
  - Accuracy issues reported per 100 visitors, and the time to fix them.
- **Scope:**
  - the 8 Southern Maine profiles at depth
  - the 20 standard profiles
  - the 26 thin profiles, to the depth the template allows (with an option to trim)
  - Town Match
  - comparisons
  - email sign-up
  - the minimal content pipeline
  - the eval harness
- **Future intents:** I2 to I6.
- **Constraints:**
  - independent by design
  - every fact dated and sourced
  - no scraping
  - web first
  - 20 hours a week
- **Open questions for the intent:**
  - town list splits (see research/town-list.md)
  - how many thin profiles v1 needs
  - Town Match inputs (how short the form can be)
  - which affiliate partner to use at the base-choice step

## Decision for Rick
Make I1 the first intent? Or start with a combined I1 plus minimal I2?
