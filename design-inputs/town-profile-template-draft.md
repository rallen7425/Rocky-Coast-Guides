# Town Profile template

- **Status:** Parked as an input for the Design stage (2026-12-13). Rick placed the template in Design and town content in Build; this draft is a starting point for spec.md, not an accepted artifact.
- **Purpose:** one profile per town. It feeds Town Match (matching towns to a traveler, family or group), the free guide pages, the automated planner and the companion.
- **Rule:** every factual field carries a source or an origin label. Opinion fields are marked as Rick's call. Nothing implies an on-site review that did not happen.

## How to use it
1. Copy the block below into `research/town-profiles/<town-id>.md` (later `content/towns/` in the repo).
2. Fill the **machine fields** (the YAML block). These are what Town Match scores against.
3. Fill the **guide fields** (the sections after the YAML). These become the town page and the planner's explanations.
4. Mark every field group with an origin:
   - `official`: town, state, NPS, operator
   - `community`: consensus from forums and groups, paraphrased
   - `rick-memory`: Rick's memory, not yet confirmed
   - `rick-verified`: Rick confirmed it recently
5. Leave `[RICK]` fields for Rick. The pipeline drafts everything else.

**Scales:** 1 to 5, where 5 means "a lot of this" or "very well suited", unless stated otherwise. Write `null` when a value is unknown; never guess.

**Example values are illustrative only.** The values in the block below show the format, using Wells as a stand-in. They are not verified facts about Wells. Real profiles are written in the Build stage.

---

```yaml
# ---------- Identity ----------
town_id: wells                      # lowercase, hyphenated, stable
name: Wells
includes: [Wells Beach, Drakes Island, Moody]   # villages and beaches covered by this profile
state: ME
region: southern-maine              # southern-maine | portland-casco-bay | midcoast | acadia-mdi | downeast | nh-seacoast | ma-north-shore
county: York
lat: null
lon: null                           # own coordinates; do not copy from Google Places
profile_depth: deep                 # deep | standard | thin
status: draft                       # draft | review | verified
last_verified: null                 # YYYY-MM-DD of the last full check
verified_by: null                   # rick | pipeline

# ---------- Town Match attributes ----------
coast_type: sandy-beach             # sandy-beach | rocky | harbor | mixed | inland-near-coast
pace: moderate                      # quiet | moderate | lively (peak summer)
walkable_stay: 2                    # 1-5: can you park once and walk to beach, food and sights?
parking_difficulty_peak: 3          # 1-5: 5 = very hard in July and August
price_band: 2                       # 1-4 relative to the Maine coast median, from a dated rate sample; 1 = below median
food_scene: 3                       # 1-5 depth and quality
food_styles: [lobster-shack, family-casual]
nightlife: 1                        # 1-5
crowds_by_month: {jan: 1, feb: 1, mar: 1, apr: 1, may: 2, jun: 3, jul: 5, aug: 5, sep: 3, oct: 2, nov: 1, dec: 1}
open_season: year-round-reduced     # year-round | year-round-reduced | seasonal
season_window: null                 # e.g. "late May to Columbus/Indigenous Peoples' Day" when seasonal
lodging_mix: [motels, cottages, vacation-rentals, campgrounds, inns]
min_stay_pattern: "weekly cottages common in July and August"   # source required
fit_kids_under_6: 4
fit_kids_6_12: 4
fit_teens: 2
fit_couples: 3
fit_empty_nesters: 3
fit_groups_multigen: 4
fit_dogs: 2                         # see dog_rules
dog_rules: "summary of beach dog seasons and hours, with source"
fit_mobility: 3                     # flat walks, accessible beach access, short distances
outdoors: 3                         # hiking, nature walks, paddling
culture_history: 2                  # museums, historic districts, arts
shopping: 2
rainy_day: 2                        # 1-5: how good the bad-weather options are
interests: [beaches, birding, antiques, tide-pools]
best_for: [families with young kids, value beach base, long beach walks]
not_for: [car-free stays, nightlife, rocky-coast scenery]

# ---------- Logistics ----------
drive_minutes:                      # typical / peak summer Saturday; source each
  boston_logan: {typical: null, peak: null}
  portland_jetport: {typical: null, peak: null}
  ogunquit: {typical: null, peak: null}
  kennebunkport: {typical: null, peak: null}
  portland_old_port: {typical: null, peak: null}
  bar_harbor: {typical: null, peak: null}
transit: [Amtrak Downeaster stop, seasonal trolley]
parking_summary: "paid beach lots; how early they fill; source"
base_for_day_trips: [ogunquit, kennebunkport, york, portland]

# ---------- Relationships (Town Match alternatives) ----------
similar_towns: [old-orchard-beach, york-beach]
cheaper_alternative_to: [ogunquit, kennebunkport]
quieter_alternative_to: [old-orchard-beach]
pairs_well_with: [kennebunkport, ogunquit]   # good two-base combinations

# ---------- Provenance ----------
confidence:                         # high | medium | low, per field group
  match_attributes: medium
  logistics: medium
  picks: medium
origin:                             # official | community | rick-memory | rick-verified, per field group
  match_attributes: community
  logistics: official
  picks: community
sources:
  - {url: "https://...", tier: 1, retrieved: "YYYY-MM-DD", covers: "beach parking"}
```

---

## Guide fields

### Headline
One sentence a traveler can act on. Example: "The value beach base for the Southern Maine coast: long sand, family-friendly, and 15 minutes from Ogunquit and Kennebunkport."

### Rick's call [RICK]
Two to four sentences in Rick's voice: verdict, who it suits, who it doesn't, and the one thing most visitors get wrong. Label any memory older than a few years with "last seen by Rick in [year]".

### Character
Two to three sentences on what the town feels like, in plain language. No promotional adjectives.

### Why base here (and why not)
- **Base here if:** ...
- **Look elsewhere if:** ...

### Top picks
Three to six picks. Each has a verdict: **Go**, **Go if** (with the condition), or **Skip**.

| Pick | Verdict | Why | Best time | Time needed | Source or origin |
|---|---|---|---|---|---|

### Instead of...
Swap cards that point to or away from this town.
- "Instead of [crowded or expensive option], try [this], because [reason]. Trade-off: [cost]."

### Seasons
- **Summer (Jul to Aug):** crowds, parking, what fills first
- **Early fall (Sep to mid Oct):** what's open, foliage, why it's good or not
- **Late fall and winter:** what stays open; who it suits
- **Spring (Apr to early Jun):** openings, black flies, mud season notes

### Plan B
- **Rain or fog:** two or three options in or near town
- **Full parking or crowds:** where to go instead, and when to come back

### Recurring events
| Event | Typical month | Source |
|---|---|---|

### Getting around
Parking, trolley, train, walking and biking; what to know before arriving.

### Questions this profile answers
Eval hooks: the questions from research/eval-questions.md that this profile should let the planner answer correctly (list the IDs).

### Rick's notes [RICK]
Prompts for a voice-memo memory session:
- What do locals do on a crowded summer Saturday?
- Which beach for which tide, and why?
- Where would you send a friend for dinner, and where would you not?
- What has changed since you were a kid, for better or worse?
- What is the one thing visitors always get wrong here?

### Change log
| Date | Change | By |
|---|---|---|
