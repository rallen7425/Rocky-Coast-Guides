# Rocky Coast Travel Planner: SDLC status

The playbook lives in the rcl-sdlc-playbook skill. This file keeps only this project's status.

## Project status
- Project: Rocky Coast Travel Planner (working name; product working title "Coast Guide")
- Studio: Rocky Coast Labs
- Stage: 2. Design (next). **Plan gate passed 2026-12-15: Rick accepted intent/v1/intent.md.** Frame gate passed 2026-12-13.
- Stage input: intent/v1/intent.md (Accepted), design-inputs/
- Stage artifact: intent/v1/spec.md (not started), plus a design canvas
- Gate: Rick signs off spec.md and resolves each flagged concern
- Repo: github.com/rallen7425/Rocky-Coast-Guides, repurposed for this project at the Plan gate (Rick, 2026-12-15). The Summer Village Life prototype that lived here is kept under archive/summer-village-life/; its last state before the move is commit `ef877b1` (a tag, `summer-village-life-final`, was made but could not be pushed from Claude's session; Rick can push it). Its live deploy source is the Rocky-Coast-Labs monorepo (apps/summer-village) since 2026-08-23. Database migrations for this project go in Rocky-Coast-Labs (studio convention). Visibility: public today; the playbook default is private (Rick's call).
- Also kept in: claude.ai Project "Rocky Coast Travel Planner"

## Intent v1 in brief (accepted 2026-12-15)
- MVP is five stages, all unlisted (reachable by URL, not locked down) until a beta: v1 content and town profiles on the content infrastructure; v2 persona matching; v3 static itineraries; v4 AI planning guide; v5 user identity (save a suggested itinerary, then edit, revise and refine it). Each stage is pushed to production for Rick only.
- v1 and v2 towns: Ogunquit, Wells, the Kennebunks (with Cape Porpoise), Old Orchard Beach, Portland, Boothbay Harbor, Camden, Bar Harbor. v3 expands the list as itineraries need it.
- v1 scope also covers points of interest, the town profile template, the town content profile, the content schema, the knowledge base and content system, an admin site, the eval harness, and content voice and rules so content does not sound AI-generated.

## Design stage: first items (from intent.md section 13)
- Open question 1 (depth for Portland, Boothbay Harbor, Camden and Bar Harbor) was not settled before acceptance; settle it first.
- Then: grouping and region drill-in, point-of-interest types, stack (A3), admin edit protection and search indexing, photos, drive time data, and the persona-fit fields.

## Parked for later stages
- Build: writing the town profiles (Rick, 2026-12-13)

## Links
- intent/v1/intent.md (Accepted)
- framing/BRIEF.md
- research/concepts-report-2026-12-13.md
- research/eval-questions.md
- research/town-list.md
- research/intent-candidates.md (sequence replaced by intent v1)
- research/swarm/ (evidence)
- research/top-100-itinerary-questions-2026-12-13.md
- research/critique-top-100-questions-2026-12-13.md
- research/personas.md (superseded)
- design-inputs/town-profile-template-draft.md
- CASE-STUDY-LOG.md
