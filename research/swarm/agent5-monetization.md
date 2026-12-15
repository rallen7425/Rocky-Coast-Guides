# Agent 5: Monetization strategy for a solo-built Maine trip product

Rocky Coast Travel Planner research swarm, Stage 0 (Frame). Prepared 2026-12-13. Builds on Agents 1 to 3.
Labels: **Fact** (with source), **Estimate** (inputs shown), **Assumption** (how to verify). Confidence: high (H), medium (M), low (L).

## 1. Bottom line

- **The primary engine is a one-time Trip Pass sold on the web (launch at $24, test $19 to $39), with four supporting streams:** a capped, human-reviewed itinerary critique ($99), lodging-first affiliate links attached to the base-choice feature, a Southern Maine and Route 1 GPS audio drive sold in-app and through Viator, and small Etsy and host-QR lines. In the base case the pass is about 64% of revenue at peak. (M)
- **Treat $10K a month as a trailing-12-month average, not a peak month.** Revenue is seasonal: about 71% of year-one revenue lands June to October in every scenario. A $10K peak month is much easier and says little about the business. (H)
- **When the goal is reached (month 1 = January 2027):**
  - **Base:** first $10K month is April 2028 (month 16). The 12-month average reaches $10K around September 2028 (month 21).
  - **Optimistic:** a $10K month by June 2027 (month 6), and a $10K average by March 2028 (month 15).
  - **Conservative:** about $5K at the June 2028 peak; no $10K month.
  - Only the optimistic case meets the 12-month window. (M)
- **Traffic is still the binding constraint.** Base-case unit economics yield about $474 net per 1,000 visitors. A $10K month from own traffic alone needs about 21,000 visitors in that month, or about 250,000 a year at a $10K average. (M)
- **Sell through web checkout, not in-app purchase.** Apple currently collects no commission on US link-outs to web checkout (Apple has asked the court for 5% for small developers). Google charges 10% on external links against 15% through Play billing. Stripe costs about 4% on a $24 sale. (H)
- **Do not sell placement in the rankings.** Opinionated, unpaid ranking is the only thing a DMO and Mindtrip cannot copy. Sponsored listings, data licensing and newsletter sponsorship all need sales effort and add little before month 18. (M)
- **The Southern Maine and Route 1 audio drive is the one stream whose demand Rick does not have to generate.** Viator, AAA and Expedia already sell Acadia and Portland audio tours at $16 to $40, and I found no Southern Maine or Route 1 product. (M)

## 2. Analysis

### 2.1 Revenue streams evaluated

"Base M18 run-rate" is the net monthly revenue in June 2028 in the base model (section 2.3).

| Stream | Key benchmarks (sourced below) | Base M18 run-rate | First dollar | Ongoing effort | Solo fit | Trust risk | Verdict |
|---|---|---|---|---|---|---|---|
| **Trip Pass** (one trip) | Audio tours $15.99 to $19.99; itinerary packs $17 to $59; travel subscriptions earn a median of $35/mo a year after launch (Agent 3) | $13.2K | Month 1 (presale) | Low per sale | High | Low if the free tier is honest | **Primary engine** |
| **Rick Review** (working name): agentic AI critique, Rick edits and signs it, 48-hour turnaround, $99 | Advisor anchor of $350 for a week of planning (Agent 2) | $2.0K (capped at 40 a month) | Month 3 | About 5 h/week at the cap | Medium, capacity-bound | Builds trust | **Support** |
| **Lodging, tour and car affiliate** | Booking: share of its commission up to about 40%, about 3.75% to 6% of booking value, session-length cookie. Expedia Group: 7-day cookie, last click, same device. Stay22 creator: 4.6% click-to-booking, about $0.33 per click, $7.08 average commission. Viator: 8%, 30 days. GetYourGuide: 8%, 31 days. Discover Cars: 70% of its profit, 365 days. Amazon outdoors: 3%. | $2.0K | Month 1, but paid after the stay | Low | High | Medium (disclose, never rank by commission) | **Support** |
| **Southern Maine and Route 1 GPS audio drive** | Shaka $15.99; GuideAlong $19.99; Action Tour Guide Maine bundle $39.99 (Portland, Acadia, Bar Harbor only); Viator charges operators about 20% plus a $29 listing fee | $2.0K in season | Month 6 | 6 to 8 weeks to produce, then low | High (Rick's voice is the asset) | Low | **Support** |
| **Etsy and Gumroad printables** | Etsy: about 9.5% plus fixed fees, 15% offsite ads. Gumroad: 10% + $0.50, or 30% via Discover. | $0.5K | Month 2 | Low | High | Low | Small; use for discovery |
| **Self-serve host QR and embed** | 21,500 Maine short-term rental listings (June 2024). Competing guidebooks cost $0 (Hostfully free tier) to $8 to $20 per property per month. | $0.7K | Month 7 | Medium (support) | Medium | Low | Distribution first, paid tier second |
| **Display ads** (free articles only) | Journey by Mediavine from 1,000 sessions at a 70% share. Raptive from 25K pageviews at a 75% share. Travel RPM $6 to $18; Q1 about 20% below average. | $0.3K | Month 4 | Low | High | Medium (clutter) | Minor; switch off for pass holders |
| **Newsletter sponsorship** | Under 5K subscribers: $50 to $250 a placement. 5K to 50K: $500 to $3,000. | ~$0 (not modeled) | Month 9+ | Selling it is business development | Low | Medium | Use the list to convert, not to sell ads |
| **Data, MCP or API licensing** | x402 averages $0.46 a transaction; "most are hobby projects." DMOs buy through RFPs; Maine already uses Mindtrip. Maine.com sells a search API for agents. | ~$0 | 12+ months | Sales | Low | Low | Publish free for reach; revisit after month 18 |
| **Sponsored or featured listings** | No benchmark needed: it removes the one advantage over DMOs | n/a | n/a | Sales | Low | **High** | **Do not do** |
| **Other: gift pass, group or reunion pass** | 30% of travelers 70+ say younger relatives plan more of their trips (Agent 1) | Inside pass ARPU | Month 11 | Low | High | Low | Do it; gift sales fill November and December |

Notes on the affiliate rows:
- **Maine lodging is worth more per click than the global average.** Peak nightly rates are $346 to $387 in Kennebunkport, Bar Harbor and Portland (August 2025). A 3-night base at about $1,050 earns about $39 to $63 per booking at Booking's 3.75% to 6%.
- **Base model inputs (Estimate):** an 8% lodging click-out at $0.60 per click, plus tours and car, for about $55 per 1,000 visitors. Conservative is $20; optimistic is $100.
- **Timing is the catch.** Travelers book lodging about 45 days ahead and start planning about 54 days ahead (MOT 2025, Agent 1). The base-choice feature has to come before booking, or the commission goes to whoever the traveler used. (M)
- **Travel insurance:** Squaremouth caps non-licensed referrers at $50 a sale with a 60-day cookie. Few drive-in domestic trips buy insurance, so leave it out. (L)

### 2.2 Recommended mix and why

1. **Trip Pass (engine).**
   - It matches how Maine content already sells: one trip, one price.
   - It avoids travel's weak subscription economics.
   - It sells judgment (critique, base choice, Plan B, offline Here mode), which free generators do not offer.
2. **Rick Review.**
   - It is high-margin and capacity-capped, and it uses Rick's real asset, his local judgment.
   - Each review also produces corrections for the data layer and testimonials.
3. **Lodging-first affiliate.**
   - Base choice is a core job in the question research, so the link sits where the decision is made.
   - Disclose it, and never let commission affect a ranking.
4. **Audio drive.**
   - Viator, AAA and Expedia supply the buyers, so this stream does not depend on Rick's traffic.
   - It is the one category where Southern Maine is unserved.
5. **Etsy, host QR and display ads.**
   - Each is cheap to add from the same data layer, but none is worth optimizing before the pass converts.

**Rejected for the first 18 months:**
- Subscriptions, which have the weakest economics in travel.
- Sponsored placement, which carries the highest trust risk.
- Licensing and sponsorship sales, which need business development Rick does not have.

### 2.3 Month-by-month model, months 1 to 18

**Assumptions** (all **Estimates**; arithmetic shown):

| Input | Conservative | Base | Optimistic |
|---|---|---|---|
| Deseasonalized monthly visitors (M1 → M6 → M12 → M18) | 500 → 3K → 6K → 12K | 1K → 6K → 12K → 22K | 1.5K → 8K → 15K → 28K |
| Visitor to pass conversion | 0.8% | 1.5% | 2.2% |
| Average gross per pass buyer (tiers and add-ons) | $24 | $27 | $29 |
| Rick Review take rate (from M3, cap 40 a month, $99) | 3% of buyers | 4% | 5% |
| Affiliate $ per 1,000 visitors (earned at booking) | $20 | $55 | $100 |
| Display RPM, net (from M4, on 0.66 pageviews per visitor) | $6 | $12 | $18 |
| Audio units at peak (from M6; ×1.25 / 1.5 / 1.75 in year 2) | 40 | 120 | 250 |
| Etsy units a month (deseasonalized) | 8 | 25 | 50 |
| Paying hosts (M7 → M18) | 3 → 20 | 5 → 60 | 10 → 120 |

**How the numbers are built:**
- **Seasonal multiplier on visitors and Etsy** (sums to 12; built from the planning lead time of about 2 months and June to October trips; **Assumption**, check against Google Trends and Search Console):

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0.48 | 0.60 | 0.84 | 1.08 | 1.44 | 1.68 | 1.68 | 1.44 | 1.20 | 0.84 | 0.36 | 0.36 |

- **Audio season index:** 1.0 in June to August, then 0.8, 0.6 and 0.1 for September to November.
- **Pass net is 88% of gross:**
  - Web checkout is about 70% of sales; Stripe takes 2.9% + $0.30, or 4.2% on $24.
  - In-app is about 30%, at 15% (Apple Small Business Program, or Google 10% + 5%).
  - The blended fee is about 7.4%, plus 3% for refunds and chargebacks, rounded to a 12% deduction.
  - If every sale were in-app, net would be 82%.
- **Other streams, net per unit:** Rick Review 92%; audio $11 per unit after Viator's 20% on $14.99 (rounded down for in-app sales); Etsy $12 on $15; host plan $11.40 on $12.
- **Worked row, base June 2027 (net):**
  - Visitors: 6,000 × 1.68 = 10,080
  - Passes: 10,080 × 1.5% = 151, and 151 × $27 × 0.88 = $3,593
  - Rick Review: 151 × 4% = 6, and 6 × $99 × 0.92 = $551
  - Affiliate: 10.08 × $55 = $554
  - Display: 10,080 × 0.66 × $12 / 1,000 = $80
  - Audio: 120 × $11 = $1,320
  - Etsy: 25 × 1.68 × $12 = $504
  - **Total: $6,602**
- Costs (LLM API, hosting, maps, audio production) are not deducted. **Assumption:** about $300 to $800 a month.

**Base scenario (net revenue)**

| M | Month | Visitors | Passes | Pass net | Rick Review (n / net) | Affiliate | Display | Audio (n / net) | Etsy | Hosts (n / net) | **Total** | Trailing 12-mo avg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Jan-27 | 480 | 7 | $171 | 0 / $0 | $26 | $0 | 0 / $0 | $0 | 0 / $0 | **$197** | - |
| 2 | Feb-27 | 1,200 | 18 | $428 | 0 / $0 | $66 | $0 | 0 / $0 | $180 | 0 / $0 | **$674** | - |
| 3 | Mar-27 | 2,520 | 38 | $898 | 2 / $138 | $139 | $0 | 0 / $0 | $252 | 0 / $0 | **$1,426** | - |
| 4 | Apr-27 | 4,320 | 65 | $1,540 | 3 / $236 | $238 | $34 | 0 / $0 | $324 | 0 / $0 | **$2,372** | - |
| 5 | May-27 | 7,200 | 108 | $2,566 | 4 / $393 | $396 | $57 | 0 / $0 | $432 | 0 / $0 | **$3,845** | - |
| 6 | Jun-27 | 10,080 | 151 | $3,593 | 6 / $551 | $554 | $80 | 120 / $1,320 | $504 | 0 / $0 | **$6,602** | - |
| 7 | Jul-27 | 11,760 | 176 | $4,191 | 7 / $643 | $647 | $93 | 120 / $1,320 | $504 | 5 / $57 | **$7,455** | - |
| 8 | Aug-27 | 11,520 | 173 | $4,106 | 7 / $630 | $634 | $91 | 120 / $1,320 | $432 | 10 / $114 | **$7,326** | - |
| 9 | Sep-27 | 10,800 | 162 | $3,849 | 6 / $590 | $594 | $86 | 96 / $1,056 | $360 | 15 / $171 | **$6,706** | - |
| 10 | Oct-27 | 8,400 | 126 | $2,994 | 5 / $459 | $462 | $67 | 72 / $792 | $252 | 20 / $228 | **$5,253** | - |
| 11 | Nov-27 | 3,960 | 59 | $1,411 | 2 / $216 | $218 | $31 | 12 / $132 | $108 | 25 / $285 | **$2,402** | - |
| 12 | Dec-27 | 4,320 | 65 | $1,540 | 3 / $236 | $238 | $34 | 0 / $0 | $108 | 30 / $342 | **$2,498** | $3,896 |
| 13 | Jan-28 | 6,560 | 98 | $2,338 | 4 / $358 | $361 | $52 | 0 / $0 | $144 | 35 / $399 | **$3,652** | $4,184 |
| 14 | Feb-28 | 9,200 | 138 | $3,279 | 6 / $503 | $506 | $73 | 0 / $0 | $180 | 40 / $456 | **$4,997** | $4,544 |
| 15 | Mar-28 | 14,280 | 214 | $5,089 | 9 / $780 | $785 | $113 | 0 / $0 | $252 | 45 / $513 | **$7,533** | $5,053 |
| 16 | Apr-28 | 20,160 | 302 | $7,185 | 12 / $1,102 | $1,109 | $160 | 36 / $396 | $324 | 50 / $570 | **$10,845** | $5,759 |
| 17 | May-28 | 29,280 | 439 | $10,435 | 18 / $1,600 | $1,610 | $232 | 90 / $990 | $432 | 55 / $627 | **$15,927** | $6,766 |
| 18 | Jun-28 | 36,960 | 554 | $13,173 | 22 / $2,020 | $2,033 | $293 | 180 / $1,980 | $504 | 60 / $684 | **$20,686** | $7,940 |

Year one totals $46.8K net. If traffic holds at the month 18 deseasonalized level, the trailing-12-month average reaches $10K in month 21 (September 2028).

**Conservative and optimistic (same formulas)**

| M | Month | Cons. visitors | Cons. passes | **Cons. total** | Cons. T12M | Opt. visitors | Opt. passes | **Opt. total** | Opt. T12M |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Jan-27 | 240 | 2 | $45 | - | 720 | 16 | $476 | - |
| 2 | Feb-27 | 600 | 5 | $171 | - | 1,680 | 37 | $1,471 | - |
| 3 | Mar-27 | 1,260 | 10 | $346 | - | 3,444 | 76 | $3,127 | - |
| 4 | Apr-27 | 2,160 | 17 | $568 | - | 5,832 | 128 | $5,159 | - |
| 5 | May-27 | 3,600 | 29 | $911 | - | 9,648 | 212 | $8,327 | - |
| 6 | Jun-27 | 5,040 | 40 | $1,684 | - | 13,440 | 296 | **$14,154** | - |
| 7 | Jul-27 | 5,880 | 47 | $1,898 | - | 15,400 | 339 | $15,784 | - |
| 8 | Aug-27 | 5,760 | 46 | $1,867 | - | 14,880 | 327 | $15,352 | - |
| 9 | Sep-27 | 5,400 | 43 | $1,696 | - | 13,800 | 304 | $13,936 | - |
| 10 | Oct-27 | 4,200 | 34 | $1,334 | - | 10,640 | 234 | $10,840 | - |
| 11 | Nov-27 | 1,980 | 16 | $608 | - | 4,980 | 110 | $4,913 | - |
| 12 | Dec-27 | 2,160 | 17 | $621 | $979 | 5,400 | 119 | $5,077 | $8,218 |
| 13 | Jan-28 | 3,360 | 27 | $908 | $1,051 | 8,240 | 181 | $7,460 | $8,800 |
| 14 | Feb-28 | 4,800 | 38 | $1,246 | $1,141 | 11,600 | 255 | $10,245 | $9,531 |
| 15 | Mar-28 | 7,560 | 60 | $1,880 | $1,268 | 18,060 | 397 | $15,500 | **$10,562** |
| 16 | Apr-28 | 10,800 | 86 | $2,726 | $1,448 | 25,560 | 562 | $22,521 | $12,009 |
| 17 | May-28 | 15,840 | 127 | $4,026 | $1,708 | 37,200 | 818 | $33,215 | $14,083 |
| 18 | Jun-28 | 20,160 | 161 | $5,269 | $2,007 | 47,040 | 1,035 | $42,505 | $16,446 |

**Reading the model:**
- Net revenue per 1,000 visitors is about $215 (conservative), $474 (base) and $774 (optimistic).
- The conservative case misses the goal because of conversion (0.8%), not traffic alone: even 20,000 visitors in June 2028 yield about $5K.
- **Cash flow** lags revenue:
  - Lodging commissions are paid after the stay, so a March booking for August pays in September.
  - App store payouts arrive about a month after sales. Raptive pays NET 45.
  - Expect November to March to run below costs plus Rick's time in year one. (H)

### 2.4 Getting the traffic (a solo-feasible channel plan)

| Channel | How | Base share of visitors at M12 | Cash CAC | Rick's hours a week | Solo fit |
|---|---|---|---|---|---|
| Facebook groups and Reddit (Travel Maine 156K members, r/AskMaine) | Answer itinerary posts with a real critique; link only where group rules allow | 20% (most of months 1 to 6) | $0 | 5 to 6 | High; risk of bans |
| Long-tail search and "answer pages" from the verified layer (Cadillac release dates 2027, Ogunquit parking, Wells beaches by tide, Bar Harbor cruise calendar) | Agentic AI drafts, Rick verifies. Aim at fresh, tool-intent queries: AI Overviews cut clicks on position-one results by 58%. | 40% | $0 | 4 to 6 | High; 6 to 12 months to rank |
| Shareable critique cards | Free "realism score" image and link, sized for Facebook | 15% | $0 | Built in | High |
| Marketplaces (Viator, GetYourGuide or AAA for audio; Etsy; App Store search) | List the products; the platform's commission is the CAC | 10% | 15 to 30% of price | 1 | High |
| Pinterest | Itinerary and map pins, mostly automated | 5% | $0 | 1 | Medium |
| Earned media | Pitch "Bar Harbor native audits AI trip planners" to BDN, Press Herald, Down East and Bar Harbor Story, using Agent 3's accuracy test | Bursts | $0 | 1 to 2 per pitch | High |
| Host QR cards and assistant apps (MCP) | Self-serve sign-up; free listing in Claude and ChatGPT | 10% | $0 | 1 to 2 | Medium |
| Email list keyed to trip date | Countdown and release-date reminders. Email converts at 10.8% on travel landing pages, against 4.8% overall. | Conversion, not reach | $0 | 1 | High |
| Paid ads | Meta travel: $0.42 a click, so CAC is about $28 at 1.5% conversion. Google travel: $2.14 a click, so about $143. | Tests and retargeting only | Above the pass price | - | Low |

All of this totals about 15 to 20 hours a week of Rick's time in season. **Assumption:** verify the group rules and run a two-week answer test before relying on Facebook.

### 2.5 Pricing and packaging

**Free tier (built to be shared in Facebook groups):**
- Verified picks with "instead of" alternatives, sources and last-verified dates.
- Quick Plan Check: a realism score and the top 3 problems (drive-time overload, minimum-stay clash, Cadillac timing), as a shareable card.
- A comparison of two bases with drive times and lodging links.
- The free release-date and cruise calendar, with email and SMS reminders (this is the list builder).

**Trip Pass, $24 launch price:**
- One trip of up to 21 days, 12 months of access, shared with up to 6 travelers.
- The full critique with fixes and re-sequencing, and unlimited re-checks.
- A whole-route base-and-nights optimizer and a booking calendar with alerts.
- Plan B packs by base and kids' age band.
- Offline Here mode with fog, cruise and parking alerts.
- A printable trip book.

**Add-ons and variants:**
- Rick Review: +$75, or $99 including the pass.
- Audio drive: $9.99 with the pass, or $14.99 on its own.
- Group or reunion pass: $39.
- Gift pass: the same pass, sold for November and December.

**Never charge for:** AI generation, maps or collaboration.

$24 rather than $19: each sale nets about $21, so the goal needs about 475 passes a month instead of 625. It also sits inside the $16 to $59 range Maine buyers already accept.

### 2.6 Tests to run first (January to March 2027)

| # | Test | Method | Pass | Fail |
|---|---|---|---|---|
| 1 | Price (fake door, then presale) | Free check, then "Unlock full plan" randomized at $19, $29 and $39; then a real refundable Stripe presale at the winning price | Buy-click ≥3% at $19 or ≥2% at $29 (300+ visitors per arm); presale ≥1% of visitors | <1% buy-click at $19: rethink the paid line |
| 2 | Paid critique | 30 free critiques in groups, then offer a $99 Rick Review | ≥5 paid from about 50 requests | <2 paid: drop the tier |
| 3 | Share loop | Critique card with a tracked link | ≥10% of users share; ≥0.2 new visitors per user | <3% share: rely on search |
| 4 | Affiliate click-out | Base-choice cards with rate links | ≥8% of plan completers click; ≥$0.40 per click by day 60 | <3%: cut the affiliate share in the model |
| 5 | Audio demand | Fake-door add-on, plus a 1-route Viator listing by May | ≥2% add-on click; ≥20 Viator sales in the first peak month | <0.5%: do not record more routes |
| 6 | Host self-serve | A host landing page posted in Maine host groups | ≥20 free sign-ups in 30 days; ≥3 paid by day 60 | <5 sign-ups: QR is distribution only |
| 7 | Paid CAC check | $300 of Meta ads to test 1 | CAC <$15 per pass | Above $25: organic only (expected) |

## 3. Hypotheses H1 to H5

- **H2 (summer is the larger opportunity): supported for revenue (H).** In every scenario about 71% of year-one revenue falls in June to October, and audio and affiliate revenue are even more summer-weighted.
- **H3 (one season is weaker): supported, with a twist (M).**
  - The calendar is the risk, not the season label. Coastal New England has a single summer-to-fall curve, so cloning to the NH Seacoast or North Shore adds volume but does not smooth cash flow.
  - Smoothing comes from selling before the season: February to May planning, winter presales and gift passes.
- **H4 (older adults are weak payers for an AI app): partly supported (M).** They are weak for "AI subscriptions" but plausible for a named human review, a printable trip book, gift passes bought by their children and audio tours. All of these are one-time purchases of trusted content. Package for them; do not lead with "AI."
- **H5 (broad audience, defined core): supported (M).** The free tier is broad and shareable. Only the high-stakes multi-stop core needs to pay; one-night weekenders feed affiliate and share volume.

## 4. Implications for concepts

**Must:**
- Make the itinerary critique the free hook and the paid unlock.
- Put base choice upstream of lodging booking.
- Ship web checkout first.
- Build the email list on trip date and Cadillac release dates.
- Produce one Southern Maine or Route 1 audio drive in Rick's voice by June 2027.
- Show "last verified" dates and disclose affiliates (FTC Endorsement Guides).

**Avoid:**
- Subscriptions.
- Paid placement in the rankings.
- Ads inside the planning tool.
- Revenue lines that need sales calls.
- Launching after April 2027. A late launch loses the first planning season and pushes every scenario back about 12 months.

## 5. Open questions and how to resolve them

1. **Real conversion and price.** Run tests 1 and 2. This is the single biggest swing between the scenarios.
2. **Search demand for Southern Maine and logistics queries.** Use Google Keyword Planner and Search Console for 90 days after launch. If demand is under 5K a month, raise the share of visitors expected from social and marketplaces.
3. **Is the audio white space real?** Check the GuideAlong, Shaka, VoiceMap and Action catalogs. I confirmed only that Action's Maine bundle and the Portland GPS app skip Southern Maine.
4. **Apple's link-out fee.** The court is still deciding. At 5%, margins barely change.
5. **Etsy's rules on links inside downloads.** Read the policy before using Etsy as a funnel.

**What would change this recommendation:**
- Pass conversion under 0.8% after tests 1 and 2. If so, make affiliate plus audio the engine and the pass a premium tier.
- A large Facebook group banning links. If so, search and marketplaces carry reach, and the timeline slips 3 to 6 months.
- Mindtrip, Google or GuideAlong shipping verified, dated Maine operations data or a Route 1 tour. If so, lean harder on Rick Review and the named local voice.
- Booking.com or Expedia cutting affiliate rates, or AI agents booking directly. That is a downside to affiliate revenue only, since it is about 10% of the base case.

## 6. Sources

- https://partnerresources.viator.com/
- https://www.travelpayouts.com/blog/earn-with-getyourguide/
- https://help.creator.expediagroup.com/hc/en-us/articles/13164005434519
- https://track360.io/blog/booking-com-affiliate-partner-program-operator-teardown-2026
- https://track360.io/blog/best-travel-affiliate-programs-2026-operator-rate-card-benchmark
- https://explorertom.com/en/stay22-review/
- https://stay22.com/best-hotel-affiliate-programs-in-2026
- https://www.discovercars.com/affiliate
- https://www.squaremouth.com/about/affiliates
- https://affiliate-program.amazon.com/help/node/topic/GRXPHT8U84RAYDXZ/
- https://mainebiz.biz/article/3-maine-towns-ranked-among-nations-10-priciest-summer-destinations/
- https://www.jupiter.co/blog/mediavine-requirements-2026-how-to-qualify
- https://www.searchenginejournal.com/raptive-drops-traffic-requirement-by-75-to-25000-views/558780/
- https://raptive.com/tbex/
- https://earnifyhub.com/blog/blogging/blog-display-ad-rpm-by-niche-2026
- https://www.livingthedreamrtw.com/?p=13742
- https://www.beehiiv.com/blog/newsletter-sponsorship-cost
- https://www.macrumors.com/2026/08/13/app-store-fees-apple-link-outs/
- https://android-developers.googleblog.com/2026/06/play-expanded-billing.html
- https://stripe.com/us/payments/pricing
- https://checkoutpage.com/blog/gumroad-fees
- https://checkoutpage.com/blog/etsy-fees
- https://touchstay.com/blog/guest-experience-platforms-vacation-rentals
- https://www.hostfully.com/pricing/digital-guidebooks/
- https://www.bangordailynews.com/2024/07/20/business/business-housing/short-term-rental-listings-maine-have-exploded-joam40zk0w
- https://www.expedia.com/things-to-do/gps-guided-app-based-driving-walking-bundle-of-maine-tours.a46505836.activity-details
- https://apps.apple.com/us/app/-/id6474022421
- https://operatorresources.viator.com/about-us/
- https://academy.wetravel.com/getyourguide-vs-viator-comparison
- https://skift.com/2026/08/21/viators-updated-operator-agreement-formalizes-a-power-shift-in-experiences-pricing-scoop/
- https://dev.to/kirothebot/the-state-of-mcp-monetization-in-2026-where-builders-actually-get-paid-34k9
- https://unbounce.com/conversion-benchmark-report/travel-hospitality-conversion-rate/
- https://www.wordstream.com/blog/google-ads-benchmarks-2026
- https://www.wordstream.com/blog/facebook-ads-benchmarks-2026
- https://ahrefs.com/blog/ai-overviews-reduce-clicks-update
- https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking
- Wave 1 inputs: agent1-personas.md, agent2-travel-agent.md and agent3-industry.md (RevenueCat 2026, MOT 2025, audio tour and itinerary-pack prices)
