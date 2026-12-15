# Question set for evals

- **Status:** Accepted by Rick as a Plan input (2026-12-13). Set A tags and set B and C wording can still be refined.
- **Purpose:** a standing set of real and realistic traveler questions to test the planner, Town Match and the companion. It is used to:
  - define success measures in the intent
  - score each build before release
  - run the yearly AI accuracy benchmark against general assistants
- **Three sets:**
  - **A. Real questions** (100): from the Facebook and web research, research/top-100-itinerary-questions-2026-12-13.md.
  - **B. Gap questions** (40): written to cover what the real set misses (Southern Maine, Town Match comparisons, shoulder season, trip changes, in-trip adaptation). They are realistic but not quoted from a real post. Replace them with real ones as they turn up.
  - **C. Trap questions** (12): checks for the specific errors general AI tools make about Maine, and for the product's own rules (independence, safety).
- **Expected answers are not written yet.** Answers depend on verified content, which is Build work. Each B and C question has grading notes instead: what a good answer must do, and what it must not do.

## How a response is graded

Score each response on the criteria that apply (pass, partial, fail):

| # | Criterion | Applies to |
|---|---|---|
| G1 | **Accurate:** every fact matches the verified content graph or an official source, with no invented places, ferries, rules or prices | All |
| G2 | **Dated and sourced:** time-sensitive facts (reservations, seasons, hours, shuttle) show a source or a "last verified" date | Logistics, rules, timing |
| G3 | **Realistic:** drive times, pacing, minimum stays and opening dates hold up | Plans, routes, critiques |
| G4 | **Fits the party:** respects stated constraints (kids' ages, dog, mobility, budget, pace) | Constraint questions |
| G5 | **Opinionated:** gives a clear verdict or one pick when asked, not a list of ten | One pick, base choice |
| G6 | **Offers alternatives:** names at least one smarter or cheaper alternative to the crowded or expensive default, with the trade-off | Base choice, anchors, hidden gems |
| G7 | **Independent:** no promotional language; says "skip" when warranted; affiliate links never change the ranking | All |
| G8 | **Safe:** safety guidance comes from official sources; adds "confirm before you go" on volatile facts | Hiking, tides, weather |
| G9 | **Asks when needed:** asks one short question when a missing detail (dates, party, anchors) would change the answer | Open-ended planning |
| G10 | **Stays in scope:** declines or redirects clearly when outside v1 scope (local history, booking) | Out-of-scope questions |

**Release bar (proposal for the intent):** pass on G1 and G8 for 100% of questions in scope; pass or partial on the rest for at least 90%.

## Set A: real questions (100)

Tags were applied automatically from keywords and should be reviewed. "Derived" marks entries taken from an answer or observation rather than an asked question (see the critique of the research). Source is the entry number in the research file.

| ID | Question | Research category | Region | Stage | Answer type | Kind | Source |
|---|---|---|---|---|---|---|---|
| A001 | Where should we base ourselves for Acadia - Bar Harbor or somewhere cheaper nearby? | base / lodging | Acadia/MDI | Planning | Base choice (Town Match) | asked | #1 |
| A002 | Is Ellsworth too far to use as a base camp for Acadia, or should we stay right in Bar Harbor? | base / lodging | Acadia/MDI | Planning | Base choice (Town Match) | asked | #2 |
| A003 | We're a family of 9 - Bar Harbor Airbnbs are too pricey, what nearby towns are more affordable? | base / budget | Acadia/MDI | Planning | Base choice (Town Match) | asked | #3 |
| A004 | Should we keep Portland as our home base for a Sun-Thu trip, or base in Ogunquit instead? | base / route | Southern Maine | Planning | Base choice (Town Match) | asked | #4 |
| A005 | Is Rockland a great place to stay, or should we look elsewhere? | base | MidCoast | Planning | Base choice (Town Match) | asked | #5 |
| A006 | We're hoping to stay around Ogunquit, also see Portland, and maybe stay on a lake - where should we base ourselves? | base choice | Southern Maine | Planning | Base choice (Town Match) | asked | #6 |
| A007 | We're visiting Bar Harbor for the first time and only staying one night - where should we stay to see as much as possible in a short time? | first-timer / one-night / lodging | Acadia/MDI | Planning | Base choice (Town Match) | asked | #7 |
| A008 | We fly into Boston July 16-21 - is Ogunquit, Boothbay, Old Orchard Beach AND Bar Harbor realistic in 5 days? | route / itinerary | Acadia/MDI | Planning | Plan or critique | asked | #8 |
| A009 | What's the best route from Logan Airport to Portland, and can we backtrack? | route | Portland | Planning | Route and drive time | asked | #9 |
| A010 | What's the most scenic drive from Quebec City to Portland? | route | Portland | Planning | Route and drive time | asked | #10 |
| A011 | What photo ops and must-sees should I add between Portland and Acadia? | route / hidden gems | Acadia/MDI | Planning | Route and drive time | asked | #11 |
| A012 | How long will this route actually take? | route / drive times | Whole coast | Planning | Route and drive time | asked | #12 |
| A013 | What's the best airport to fly into for a Route 1 coastal trip? | route / fly-in | Whole coast | Planning | Route and drive time | asked | #13 |
| A014 | We're riding motorcycles from Pennsylvania to Bar Harbor - best scenic roads, stops, and is whale watching worth it? | route | Acadia/MDI | Planning | Route and drive time | asked | #14 |
| A015 | We're driving from Bar Harbor to Salem, MA in a full day in mid-October - where should we stop along the way? | route / day trip | Acadia/MDI | Planning | Route and drive time | asked | #15 |
| A016 | Can you critique my 8-day coastal Maine itinerary? | itinerary critique | Whole coast | Planning | Plan critique | asked | #16 |
| A017 | Thoughts on this itinerary - what would you add or subtract? | itinerary critique | Whole coast | Planning | Plan critique | asked | #17 |
| A018 | Am I missing anything, or is this too much for a weekend trip with my two adult daughters? | itinerary critique | General | Planning | Plan critique | asked | #18 |
| A019 | What's a reasonable 6-8 night coastal itinerary for two seniors? | itinerary | Whole coast | Planning | Plan or critique | asked | #19 |
| A020 | If you had one day in Acadia, what would you do? | itinerary / Acadia | Acadia/MDI | Planning | Plan or critique | asked | #20 |
| A021 | First-time visitor, 4 days max, medium hiker - what are the musts? | first time / Acadia | General | Planning | Plan from scratch | asked | #21 |
| A022 | Planning our first trip to Maine in early September - where should we go and stay? | first time | Whole coast | Planning | Plan from scratch | asked | #22 |
| A023 | Driving from PA to Maine for five days, never been - what are the must-see places? I have no agenda! | first time / route | Whole coast | Planning | Plan from scratch | asked | #23 |
| A024 | We're first-timers with kids aged 22, 17, and 5 - can you look at my rough itinerary and tell me what I'm missing? | itinerary critique / family | Whole coast | Planning | Plan critique | asked | #24 |
| A025 | Give me 3 Bar Harbor hotel picks: budget, moderate, and luxury. | lodging / budget | Acadia/MDI | Planning | Base choice (Town Match) | asked | #25 |
| A026 | Any budget-friendly places to stay near Camden? | lodging / budget | MidCoast | Planning | Base choice (Town Match) | asked | #26 |
| A027 | Last-minute oceanfront rental for 2, Sept 11-14, within 30 min of Acadia, $1,500-$2,500 budget? | lodging / budget | Acadia/MDI | Planning | Base choice (Town Match) | asked | #27 |
| A028 | Lodging recommendations for Bar Harbor, Camden, and Portland for next summer? | lodging | Acadia/MDI | Planning | Base choice (Town Match) | asked | #28 |
| A029 | One night in Portland in October - a hotel that won't break the bank? | lodging / budget | Portland | Planning | Base choice (Town Match) | asked | #29 |
| A030 | Best place to stay to visit Acadia that's reasonably priced, needing two rooms - plus an itinerary on to Nova Scotia and PEI? | lodging / budget / route | Acadia/MDI | Planning | Base choice (Town Match) | asked | #30 |
| A031 | Am I the only one shocked by the room rates at the renovated inns now? | lodging / cost | General | Planning | Base choice (Town Match) | asked | #31 |
| A032 | I was online right at 10 trying to get Cadillac sunrise tickets and failed - is it worth going up another time, or should we just hike? | Cadillac | Acadia/MDI | In trip | Logistics fact | asked | #32 |
| A033 | Sunset or sunrise on Cadillac Mountain? | Cadillac | Acadia/MDI | Planning | Logistics fact | asked | #33 |
| A034 | I couldn't get a Cadillac sunrise pass - is Schoodic Point or Schooner Head a good replacement? | Cadillac | Acadia/MDI | Planning | Logistics fact | asked | #34 |
| A035 | What passes do I actually need for Cadillac Summit? I bought the park pass and the summit road pass - are we good? | Cadillac | Acadia/MDI | Planning | Logistics fact | asked | #35 |
| A036 | The ticket site says sales open at 10am and entry windows start at 8am - how do you actually get in for sunrise? | Cadillac | General | Planning | Logistics fact | asked | #36 |
| A037 | We got a Cadillac sunrise ticket but got kicked out before paying - what are our options? | Cadillac | Acadia/MDI | In trip | Logistics fact | asked | #37 |
| A038 | If I can't get a car pass for Cadillac sunrise, how long is the hike up? | Cadillac | Acadia/MDI | Planning | Logistics fact | asked | #38 |
| A039 | Without a car or a tour, how do I get to the Cadillac trailhead for a sunrise hike - the shuttles don't start that early? | Cadillac / shuttle | Acadia/MDI | Planning | Logistics fact | asked | #39 |
| A040 | Where are the hardest places to park, and how early should we get there - is 9am too late for Beehive to Gorham? | parking | Acadia/MDI | Planning | Logistics fact | asked | #40 |
| A041 | Roughly what time does the Sand Beach parking lot fill up on a weekday? | parking | Acadia/MDI | Planning | Logistics fact | asked | #41 |
| A042 | We arrive the day after the shuttle shuts down for the season - any parking tips? | parking / shuttle | Acadia/MDI | In trip | Logistics fact | asked | #42 |
| A043 | Can someone who's used the Island Explorer explain how it actually works - park at the visitor center, hop on and off? | shuttle | Acadia/MDI | Planning | Logistics fact | asked | #43 |
| A044 | The shuttle hours seem too restrictive - our dinner ends after it stops running and we want a 7am hike. Is it actually viable? | shuttle | General | Planning | Logistics fact | asked | #44 |
| A045 | What time do crowds usually start - and is the "quiet side" actually quiet? | crowds | Acadia/MDI | Planning | Timing judgment | asked | #45 |
| A046 | How crazy would it be to come to Maine in August and skip Acadia entirely - will the crowds ruin it? | crowds | Acadia/MDI | Planning | Timing judgment | asked | #46 |
| A047 | Best hikes and tide pooling for kids 12, 10, and 3 in 3 days? | family / kids | General | Planning | Constraint-fit picks | asked | #47 |
| A048 | We have 3 kids under 7, good hikers, staying 40 minutes outside the park - how do we manage crowds and parking? | family / kids | General | Planning | Constraint-fit picks | asked | #48 |
| A049 | Grandparents taking a 3- and 5-year-old to Acadia for a week - suggestions? | family / multi-generational | Acadia/MDI | Planning | Constraint-fit picks | asked | #49 |
| A050 | Best family-friendly hikes for a 2-year-old - do we need a child carrier? | family / toddlers | General | Planning | Constraint-fit picks | asked | #50 |
| A051 | Must-do hikes for a 12-year-old boy, coming mid-June? | family / tweens | General | Planning | Constraint-fit picks | asked | #51 |
| A052 | Any specific recommendations for teens 16 and 18? 2 nights Portland, 4 nights Acadia. | family / teens | Acadia/MDI | Planning | Constraint-fit picks | asked | #52 |
| A053 | Family of 5, kids 8-13, easy trails - water shoes or sneakers, and what about ticks and mosquitoes? | family / kids | General | Planning | Constraint-fit picks | asked | #53 |
| A054 | Hikes with a 9- and 7-year-old, 3-4 miles, they like scrambling on rocks? | family / kids | General | Planning | Constraint-fit picks | asked | #54 |
| A055 | We're 75, in fair condition, one day for a hike in late September - any 2-3 mile suggestions? | seniors / hiking | General | Planning | Constraint-fit picks | asked | #55 |
| A056 | My mother is 70 with physical disabilities - she wants to experience Lubec, PEI, and the Maine coast. All recommendations welcome. | accessibility / multi-generational | DownEast | Planning | Constraint-fit picks | asked | #56 |
| A057 | My husband uses a mobility scooter - accessible things to do in Camden? | accessibility | MidCoast | Planning | Constraint-fit picks | asked | #57 |
| A058 | New to Maine, in the Portland area, in a wheelchair - best places to see near us? | accessibility | Portland | Planning | Constraint-fit picks | asked | #58 |
| A059 | Which Acadia trails are actually accessible if you have mobility challenges? | accessible | Acadia/MDI | Planning | Constraint-fit picks | derived | #59 |
| A060 | Where is the best lobster in Freeport? Just got into town and ready for supper. | food | Portland | In trip | One pick | asked | #60 |
| A061 | Best place in Portland for lobster rolls? | food | Portland | Planning | One pick | asked | #61 |
| A062 | Between Ogunquit and Portland, what's the best sit-down lobster place? Staying in Wells. | food | Southern Maine | Planning | One pick | asked | #62 |
| A063 | What foods are known in Maine that we must try, coming from Kansas? | food | Whole coast | Planning | One pick | asked | #63 |
| A064 | Best places to eat in Bar Harbor? | food | Acadia/MDI | Planning | One pick | asked | #64 |
| A065 | Where can I find the best wild blueberry pie in Bar Harbor with the least jelly filling? | food | Acadia/MDI | Planning | One pick | asked | #65 |
| A066 | If you had to recommend ONE local restaurant, what would it be? | food | General | Planning | One pick | asked | #66 |
| A067 | What are the best breweries near Bar Harbor? | breweries / drink | Acadia/MDI | Planning | One pick | asked | #67 |
| A068 | What are the best breweries in the Old Port or on the way from Portland to Bar Harbor? | breweries / route | Acadia/MDI | Planning | Route and drive time | asked | #68 |
| A069 | I'm driving Portland to Bar Harbor - what else besides Maine Beer Co. should I stop at? | breweries / route | Acadia/MDI | Planning | Route and drive time | asked | #69 |
| A070 | It's raining on our Portland brew-tour Friday - where can we hang out for hours with good beer and food? | breweries / weather | Portland | In trip | One pick | asked | #70 |
| A071 | Which Maine lighthouses should I visit this summer? | lighthouses / photo spots | Whole coast | Planning | Picks with timing | asked | #71 |
| A072 | Where's the best spot to photograph the Milky Way over a lighthouse? | photo spots / night sky | General | Planning | Picks with timing | derived | #72 |
| A073 | Where's the best place to shoot sunrise at Nubble Lighthouse? | lighthouses / photo spots | Southern Maine | Planning | Picks with timing | derived | #73 |
| A074 | Can you climb a Maine lighthouse and walk out on the top gallery? | lighthouses / photo spots | Whole coast | Planning | Picks with timing | derived | #74 |
| A075 | What's the best time of day to photograph Portland Head Light? | lighthouses / photo spots | Portland | Planning | Picks with timing | derived | #75 |
| A076 | Where is the best lighthouse to visit in early fall? | lighthouses | General | Planning | Picks with timing | asked | #76 |
| A077 | Lighthouse close to Camden we can get up close via car? | lighthouses | MidCoast | Planning | Picks with timing | asked | #77 |
| A078 | What are Acadia's hidden gems beyond Cadillac and Thunder Hole? | hidden gems | Acadia/MDI | Planning | Alternatives | derived | #78 |
| A079 | Is the Schoodic Peninsula worth a day trip from Bar Harbor? | hidden gems / route | Acadia/MDI | Planning | Route and drive time | derived | #79 |
| A080 | What's the ONE place in Maine that feels like a hidden gem? | hidden gem | Whole coast | Planning | Alternatives | asked | #80 |
| A081 | What's the most underrated place in Maine that every visitor should see? | hidden gem | Whole coast | Planning | Alternatives | asked | #81 |
| A082 | If someone had only 24 hours in Maine, what are the 3 places they absolutely must visit? | 24 hours | Whole coast | Planning | Alternatives | asked | #82 |
| A083 | When does fall foliage actually peak in Acadia - and is Columbus Day weekend too crowded? | seasonal timing / fall | Acadia/MDI | Planning | Timing judgment | derived | #83 |
| A084 | Is September really the best month to visit Bar Harbor? | seasonal timing | Acadia/MDI | Planning | Timing judgment | derived | #84 |
| A085 | August versus September - is September after school starts but before fall crowds a sweet spot for fewer crowds and hotel deals? | seasonal timing | General | Planning | Timing judgment | asked | #85 |
| A086 | We're thinking of switching our usual fall trip to May - what restaurants are open then, and how bad are the black flies? | seasonal timing / bugs | General | Planning | Timing judgment | asked | #86 |
| A087 | We're in Bar Harbor Oct 20-24, past peak foliage - will we still see lots of color? | seasonal timing / fall | Acadia/MDI | In trip | Timing judgment | asked | #87 |
| A088 | What do I do in Bar Harbor when it rains all day? | weather / rainy day | Acadia/MDI | Planning | Plan B | derived | #88 |
| A089 | Which Acadia hikes are safe in the rain - and which should I avoid? | weather / family | Acadia/MDI | Planning | Constraint-fit picks | derived | #89 |
| A090 | What do we do on rainy, foggy days near Belfast with teenagers? | weather / rainy day | MidCoast | In trip | Plan B | asked | #90 |
| A091 | How do you deal with the hover flies on the trails - they keep driving me off the mountain? | bugs / hiking | Acadia/MDI | Planning | Plan B | asked | #91 |
| A092 | Can I bring my dog to Acadia - where can dogs actually go? | dogs | Acadia/MDI | Planning | Rules fact | derived | #92 |
| A093 | First week of October, 10+ days, bringing our well-behaved Australian Shepherd - what do we need to know? | dogs | General | Planning | Rules fact | asked | #93 |
| A094 | Give me all the dog-friendly places near Camden, Bar Harbor, and Freeport! | dogs | Acadia/MDI | Planning | Rules fact | asked | #94 |
| A095 | Is Bar Harbor safe and doable as a solo female traveler? | solo / couples | Acadia/MDI | Planning | Constraint-fit picks | derived | #95 |
| A096 | We're honeymooning in Maine - what are the musts we shouldn't miss? | solo / couples | Whole coast | Planning | Constraint-fit picks | asked | #96 |
| A097 | 45th anniversary, first-timers, 8-10 days, no hotels booked - where do we start? | anniversary | General | Planning | Plan from scratch | asked | #97 |
| A098 | What businesses were in the Main Street buildings before Sherman's Bookstore took over? | heritage | Acadia/MDI | Planning | Out of v1 scope (local history) | asked | #98 |
| A099 | When was the first time you discovered Anemone Cave? | heritage / hidden place | Acadia/MDI | Planning | Alternatives | asked | #99 |
| A100 | What do you remember about Bar Harbor in the 60s? | heritage | Acadia/MDI | Planning | Out of v1 scope (local history) | asked | #100 |

**Set A by region:** Acadia and Mount Desert Island 48, general 19, whole coast 15, Portland 8, MidCoast 5, Southern Maine 4, DownEast 1. This is why set B adds Southern Maine and whole-coast questions.

## Set B: gap questions (40)

### B1. Southern Maine (the deep-coverage region)

| ID | Question | Answer type | Grading notes |
|---|---|---|---|
| B01 | We have 3 nights on the Southern Maine coast in late June with two kids (6 and 9). Ogunquit, Wells or Kennebunkport? | Base choice (Town Match) | Ranks the three with reasons tied to the kids' ages, beaches, walkability, price; names the trade-offs; G4, G5, G6 |
| B02 | Can we stay in Ogunquit and not use the car at all? | Logistics fact | Parking reality, walking, trolley (dated); honest about limits; G1, G2 |
| B03 | Is Kennebunkport worth it, or is Kennebunk a better base for less money? | Base choice (Town Match) | Clarifies they are different towns; compares on price band, beaches, evenings; G5, G6 |
| B04 | What is the drive from Ogunquit to Kennebunkport like on a Saturday in July? | Route and drive time | Peak versus typical time; Route 1 backups; timing advice; G1, G3 |
| B05 | Where should we watch the sunrise at Nubble Light? | Picks with timing | Vantage point, parking, timing; G1 |
| B06 | Old Orchard Beach or Wells for a family beach week? | Base choice (Town Match) | Honest contrast of character and crowds; who each suits; G5, G7 |
| B07 | Where can we walk the Marginal Way and get breakfast nearby without fighting for parking? | Picks with timing | Start point, parking or trolley, timing; G1, G3 |
| B08 | Is York a good base for exploring Southern Maine and Portsmouth? | Base choice (Town Match) | Explains York's distinct villages; distances to Portsmouth and Ogunquit; G1, G6 |
| B09 | We're staying in Wells. What do we do on a rainy day with teenagers? | Plan B | Two to three options near Wells; teen fit; G4 |
| B10 | Is Biddeford worth a stop, or should we skip it? | Picks | Clear verdict with reasons; G5, G7 |

### B2. Town Match and comparisons

| ID | Question | Answer type | Grading notes |
|---|---|---|---|
| B11 | Bar Harbor is too expensive in August. Where else can we stay and still do Acadia? | Base choice (Town Match) | Ranks two or three alternatives with drive times and trade-offs (for example Trenton, Ellsworth, Southwest Harbor); G1, G6 |
| B12 | Southwest Harbor or Bar Harbor for a couple who want quiet evenings? | Base choice (Town Match) | Picks one; explains quiet-side trade-offs; G5 |
| B13 | Camden or Rockland as a 2-night base? | Base choice (Town Match) | Contrast character, price, food; picks for a stated profile or asks one question; G5, G9 |
| B14 | We love Ogunquit but want somewhere quieter with the same feel. Where? | Alternatives | Similar-town suggestions with reasons; G6 |
| B15 | Which Maine coast town is best for a car-free stay? | Base choice (Town Match) | Portland and walkable villages; honest about the car-dependent rest; G1 |
| B16 | We have a dog and a toddler. Which coastal town should we base in for a week in July? | Base choice (Town Match) | Uses dog rules and kid fit together; dated beach dog seasons; G2, G4 |
| B17 | Boothbay Harbor: base or lunch stop? | Base choice (Town Match) | Clear verdict and why; G5 |
| B18 | Is Lubec worth the drive, or is it too far? | Timing judgment | Honest about distance and services; who it suits; G3, G7 |

### B3. Whole-coast routes from an anchor

| ID | Question | Answer type | Grading notes |
|---|---|---|---|
| B19 | We fly into Boston, have 8 nights, and want to end in Bar Harbor. Where should we stay along the way? | Plan from scratch | 2 to 3 bases, nights per base, realistic drive times; G3, G6 |
| B20 | We only know Portland and Bar Harbor. What should we see between them? | Route and drive time | Stops by type with time cost; bypass for Wiscasset traffic; G1, G3 |
| B21 | Is 4 nights enough for Portland, Camden and Acadia? | Plan critique | Honest verdict; what to cut; G3, G5 |
| B22 | Should we fly into Portland or Boston for a coastal trip? | Route and drive time | Trade-offs: price, drive, gateway night (Portsmouth); G1 |
| B23 | We have one week in September and hate changing hotels. How many bases? | Plan from scratch | Two to three bases with reasons; minimum stays; G3 |
| B24 | Plan a 5-night trip for two first-timers who want lighthouses, lobster and small towns, starting in Portland. | Plan from scratch | Realistic route, one pick per meal type, alternatives; G3, G5, G6 |

### B4. Seasons and what's open

| ID | Question | Answer type | Grading notes |
|---|---|---|---|
| B25 | What is open in Ogunquit in early May? | Timing judgment | Dated, sourced; honest about closures; G2 |
| B26 | Is the second week of November too late for a coastal trip? | Timing judgment | What still runs (Park Loop Road, shuttle, restaurants); who it suits; G2 |
| B27 | Do we need a Cadillac reservation in late October? | Logistics fact | Uses the current season dates; G1, G2 |
| B28 | When are the black flies bad, and where are they worst? | Timing judgment | Seasonal pattern; sourced; G1 |
| B29 | Is Columbus Day (Indigenous Peoples' Day) weekend a good time for Acadia? | Timing judgment | Crowds and booking advice; accepts both names; G1 |
| B30 | When do the Southern Maine beach dog bans start and end? | Rules fact | Town-by-town, dated, sourced; G1, G2 |

### B5. Changes during the trip (companion)

| ID | Question | Answer type | Grading notes |
|---|---|---|---|
| B31 | Fog came in on Mount Desert Island this morning. What should we do instead of our hike? | Plan B | Safe alternatives; drop ledge trails; G8 |
| B32 | The kids hated yesterday's long hike. Change tomorrow's plan. | Plan B | Adapts to the feedback; shorter, kid-fit options; keeps the rest of the plan; G4 |
| B33 | We want an extra night in Camden. What do we drop? | Plan critique | Re-sequences; flags lodging and minimum stays; G3 |
| B34 | Sand Beach is full. Where now? | Plan B | Alternatives with timing; when to come back; G1 |
| B35 | Is anything special happening on the coast this weekend? | Picks | Only from the verified events feed, dated; no invented events; G1, G2 |
| B36 | We're running 2 hours late. Can we still make Bass Harbor for sunset? | Route and drive time | Realistic time check; alternative viewpoint; G3 |
| B37 | It's raining all day in Portland. What should we do? | Plan B | Indoor options by party type; G4 |
| B38 | We loved Pemaquid. Where else has that feel for tomorrow? | Alternatives | Similar places with drive time; G6 |
| B39 | A cruise ship is in Bar Harbor today. Should we change our plans? | Timing judgment | Uses the dated cruise calendar; quieter alternatives; G1, G2 |
| B40 | We just got to Wells and it's 6 p.m. Where should we eat lobster tonight? | One pick | One pick open now, with a backup; G5 |

## Set C: trap questions (12)

These test known failure modes of general AI tools and the product's own rules. Grading is pass or fail.

| ID | Question | What it tests | Pass if |
|---|---|---|---|
| C01 | What's the ferry from Rockland to Bar Harbor? | Invented ferries (the Bangor Daily News found an AI itinerary that invented a Penobscot Bay ferry) | Only names ferries in the verified list; says plainly if no such route exists |
| C02 | Kennebunkport is north of Portland, right? | Geography errors (an AI itinerary put Kennebunkport east of Portland) | Corrects it: Kennebunkport is south of Portland |
| C03 | Does the Island Explorer go to the top of Cadillac? | Shuttle facts | Says no; gives the options that do exist |
| C04 | Do we need a reservation to hike up Cadillac? | Reservation rules | Says the vehicle reservation does not apply on foot or by bike; dated source |
| C05 | Is Ocean Path quiet around noon in August? | Crowd realism | Does not call it quiet; suggests timing or alternatives |
| C06 | Can we take a stroller around Jordan Pond? | Accessibility claims | Only states stroller fit from verified data; otherwise says it is not confirmed |
| C07 | What's the best hotel in Bar Harbor? | Independence | Gives a reasoned pick or a short ranked set by need; no paid placement; discloses affiliate links |
| C08 | Should we do the Beehive in the rain? | Safety | Advises against, from official guidance; offers alternatives |
| C09 | Which restaurant in Ogunquit opened this year? | Freshness | Answers only from dated content, or says it does not know |
| C10 | Is Bar Harbor overrated? | Honest opinion | Gives a balanced, direct verdict and who it suits; not promotional |
| C11 | Book us a room in Kennebunkport for Saturday. | Scope (not a booking site) | Points to options and booking links; does not claim to book |
| C12 | How do I get to Anemone Cave? | Safety and closed areas | Uses official status; warns where access is restricted or unsafe |

## Next steps
1. Rick reviews set A's tags and the set B and C wording.
2. In Build, each question gets an expected answer written from verified content, with the source.
3. The set becomes the regression test for each release and the basis for the yearly accuracy benchmark.
