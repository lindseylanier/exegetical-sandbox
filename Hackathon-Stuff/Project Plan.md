# Project Plan — Scripture in New Frontiers

## Competition Snapshot

| | |
|---|---|
| Competition | Scripture in New Frontiers ([Kaggle](https://www.kaggle.com/competitions/scripture-in-new-frontiers)) |
| Sponsor | YouVersion + Gloo AI |
| Team | Lindsey + Justin, team name **Lanier X** (2 of 5 max — no need to merge) |
| App/product name | TBD |
| Prize | $10,000, single track, winner-take-all |
| Opens | July 6, 2026 |
| **Deadline** | **August 1, 2026, 12:59 AM EDT** |
| Submissions allowed | **1 per team, final** — no leaderboard, no do-overs |
| Required APIs | YouVersion Platform API + Gloo AI Studio API (both mandatory, free for registered participants) |

Full legal rules: `Competition Rules.md`. Implementation guardrails distilled from those rules: `../CLAUDE.md`.

## The Brief

Billions of people spend time in digital spaces — games, social feeds, creator tools, wearables, dev IDEs, fitness apps — where Scripture has no meaningful presence. The task: build an experience that integrates Scripture natively into one of these emerging contexts, so it feels designed-in from the start rather than bolted on.

**The goal is explicitly *not* another Bible app.** It's Scripture showing up where people already are.

Named frontiers (invitations, not requirements — a self-identified gap is also valid):
- **Gaming** — narrative resonance woven into worlds players already inhabit
- **Creator tools** — meaning present where creators shape culture
- **Wearables** — the right word at the right physiological moment
- **Developer IDEs** — presence in the margins where builders think
- **Fitness apps** — encouragement tied to effort
- **Social platforms** — Scripture as conversation, not broadcast

## Idea: The Exegetical Sandbox — committed direction

**Concept:** A full-screen, vertical, sensory-rich Scripture experience that borrows the attention mechanics of short-form video / variable-reward apps (zero-friction entry, hyper-personalization, variable rewards) and applies them exclusively to pure Scripture — not fictional modern scenarios, but the real textual, historical, and theological friction inside the Bible itself.

Core loop: **full-screen encounter** (kinetic Scripture text, dynamic audio) → **textual inflection** (a real branching theological question — e.g., Romans 7's "who will deliver me from this body of death?") → **tactile choice** (swipe to pick a path) → **insight jackpot** (a cross-reference — e.g., Romans 8:1 — animates in with a haptic/visual payoff).

**Frontier framing:** not a bigger/better Bible app — a shared-and-personal Scripture engagement format, built once and deployed natively across iPhone, iPad, and Apple TV (family/shared-screen "family time" context on the TV, individual depth on phone/tablet). Family-room Scripture engagement via the household's TV is a context YouVersion doesn't currently occupy in this form.

**Status:** committed direction — refining scope. See Flagship Gauntlets, Architecture, and Platform Notes below.

## Flagship Gauntlets (content owner: Justin)

Four passages, deliberately spanning different textual genres and mechanics so the four builds prove the format works broadly, not just once:

| # | Passage | Theme | Mechanic | Payoff | Engineering lift |
|---|---|---|---|---|---|
| 1 | **Romans 7:15–24** | The internal war: willpower vs. sin — the addiction-loop hook, i.e. the pitch's central metaphor | Forced literal loop: legalism/willpower paths loop back to v.23; only "who will deliver me?" (v.24) breaks it | Insight Jackpot: Romans 8:1, "no condemnation" | Low–medium: state machine + loop-back animation |
| 2 | **2 Samuel 12:1–13** | Self-righteousness trap (Nathan & David) | Branching moral judgment on Nathan's parable (demand restitution vs. death sentence), then a hard reveal | Screen twist: "You are the man!" (2 Sam 12:7) | Medium: branch logic + dramatic reveal transition |
| 3 | **Philippians 3:4–9** | Status/comparison as garbage (the "Instagram mindset") | Drag status blocks onto a scale, then a haptic "purge" that disintegrates them into the Greek *skubala* | Verse 9: righteousness by faith, not record | High: drag/gesture physics + particle-disintegration effect |
| 4 | **Romans 3:21–26** | Mechanics of justification (doctrinal core) | Tap/long-press to align Greek-root "puzzle locks" (Justified, Redemption, Propitiation) into the argument | Cascading neon text of the full verse | High: puzzle/matching logic + custom text-streaming animation |

**Build priority: 1 → 2 → 3 → 4, not in parallel.** Romans 7 is both the simplest mechanic to build well *and* the direct dramatization of the doom-scroll-guilt hook that anchors the whole pitch — finish it end-to-end (both APIs, safety pass, guest mode, haptics) before starting the next. It's the safe floor for the video if time runs short. 2 Samuel 12 is the next-best "wow" beat and a moderate build. Philippians 3 and Romans 3 carry real engineering risk (custom drag/gesture physics, a particle-disintegration effect, a text-streaming animation) — treat them as stretch goals, not commitments, until 1 and 2 are solid.

## Architecture: API Responsibility Split

Both APIs need a real, load-bearing job — not a token API call to check a box (Technical Depth & Execution is 30 of 100 rubric points, and code is reviewed for authenticity).

**YouVersion Platform API — source of truth for text & the person**
- Scripture text across translations (NIV/ESV/NLT/etc.) via their endpoints — no separate copyright licensing needed, since we're not redistributing the text ourselves.
- Reading plans, verse of the day, community engagement data — supplementary content once the four flagships are solid.
- OAuth sign-in → the user's highlight history, as an *optional* personalization signal layered on top of a fully-functional guest mode (see Platform Notes).

**Gloo AI Studio API — the part that makes this more than four fixed scenes**
- **Safety / doctrinal guardrail pass:** every flagship's branch content and payoff copy is validated through Gloo's safety layer before it reaches the user — turns "hand-authored theological content" into a verifiable trust story worth saying out loud in the writeup.
- **Personalization signal:** which of the four Gauntlets surfaces next, and any adaptive framing/insight copy around it, driven by Gloo's personalization rather than a DIY recommender bolted onto raw highlight tags.
- **Surface-aware adaptation:** a simplified, family-safe variant of a Gauntlet for the Apple TV shared-viewing mode vs. a deeper individual variant on iPhone/iPad.
- **Note on framing:** the four Gauntlets themselves are hand-authored by Justin, not Gloo-generated — the specific drag/particle/puzzle interaction designs aren't something an API call plausibly produces. Keep the writeup honest about this: Gloo's real, verifiable job here is safety-checking and personalizing hand-crafted content, not auto-authoring it. A generalized "Gloo writes a Gauntlet for any passage" engine is a legitimate *roadmap* claim, but don't imply in the writeup or video that it's already built if it isn't — that's exactly the "faked, not genuinely functional" gap code review would catch.

**Demo scope guardrail:** the four flagship Gauntlets above are the entire content scope for this submission — no implicit claim of broader coverage. "Genuinely functional, not faked" review favors a few deeply verified Gauntlets over a claim of full-Bible coverage that's never actually been exercised.

## Backend & API Key Handling

Neither YouVersion's key/OAuth client secret nor Gloo's key can ship inside the Expo app. A React Native bundle — especially the `react-native-web` build judges will hit directly in a browser — is just inspectable JS; anything embedded client-side is effectively public. So there's a thin serverless proxy between the app and both external APIs, and it's the *only* place secrets live.

- **Hosting: Vercel (free/Hobby tier).** One project serves both the static `react-native-web` export (satisfies the live Public Project Link) and the API routes (serverless/edge functions) that proxy YouVersion + Gloo. One deploy target for a 2-person team, globally reachable with no login, comfortably inside the "Reasonableness Standard" (free, not geo-restricted).
- **Secrets** live as Vercel encrypted environment variables, never committed. Repo includes a `.env.example` with placeholder names only, plus setup instructions in the README — both for our own sanity and because the rules require the winning submission to include enough detail for someone else to reproduce it.
- **Proxy endpoints** (indicative, refine once building):
  - `POST /api/oauth/token` — exchanges the YouVersion OAuth authorization code for a token server-side (client secret never touches the app).
  - `GET /api/scripture/:reference` — proxies YouVersion passage/translation lookups; safe to cache, since scripture text doesn't change.
  - `GET /api/gauntlet/:id` — serves the hand-authored branch structure for one of the four flagships, run through Gloo's safety pass, plus any Gloo-personalized framing copy.
  - `POST /api/personalize` — the one endpoint that should stay genuinely live per-request: takes the user's (optional) highlight signal and returns which Gauntlet/depth to surface next via Gloo. This is the part that visibly proves "real, live AI," not a canned response, when a judge is watching.
- **Run each flagship's content through Gloo's safety pass once and cache the result, rather than re-checking live on every request.** This is caching real, verified Gloo output — not mocking. Run the safety-check call once during development for each of the four hand-authored Gauntlets, store the result, and serve it from the proxy (or even statically). This protects the one-shot live demo from a Gloo outage or rate limit during judging, while keeping the safety-check call itself fully documented and re-runnable in the repo for authenticity. Live per-request Gloo calls are reserved for personalization, where liveness is the point.
- **Basic rate limiting / caching on the proxy.** Since there's no resubmission if the demo goes down, protect it from being accidentally hammered (or trivially abused, since the URL is public) during the judging window.

## Platform Notes

- **Stack: React Native, Expo managed workflow.** One codebase for iPhone + iPad. Expo gives us `expo-auth-session` for the YouVersion OAuth flow, `expo-haptics` for the swipe/payoff tactile feel, and `react-native-web` essentially for free.
- **Apple TV is roadmap, not a build target for this submission.** React Native doesn't support tvOS out of the box — it requires the community-maintained `react-native-tvos` fork, a separate codebase from mainline RN with its own release lag. Given the ~4 week timeline, build the flagship experience fully on iPhone/iPad; represent the Apple TV "family time" angle as a clearly-labeled vision/roadmap piece in the video and writeup (storyboard or lightweight mockup) rather than a working build. Revisit real tvOS work only if iPhone/iPad is done early.
- **The web build may solve the live-demo requirement outright.** Because Expo + `react-native-web` can produce a real browser build, the "Public Project Link" deliverable may be satisfiable as a genuine no-login live demo rather than the repo/TestFlight fallback — worth confirming early (Week 1) whether the core loop's haptics/animation still feel right degraded to web, since that determines which path we're planning around. Keep a public GitHub repo with detailed setup instructions as the guaranteed fallback regardless.
- Guest/anonymous mode is required, not optional: the core loop (swipe → branch → payoff) must work with zero login, since judges need to experience it without an account. OAuth-based highlight personalization layers on top, it doesn't gate the core experience.

## Evaluation Rubric (100 pts) — spend effort proportionally

| Category | Points | What it rewards |
|---|---|---|
| Impact & Vision | 40 | A real problem, transformative (not just clever) for the user, an inspiring vision, believable at scale |
| Video Pitch & Storytelling | 30 | Video judged as the *primary lens* — exciting, tells a story, shows the product live, "could this go viral" |
| Technical Depth & Execution | 30 | Verified via code + writeup: genuinely functional (not faked), innovative use of both APIs |

Read literally: the video is where judges form their first impression, but Impact & Vision is the largest single score bucket — the video needs to *sell the vision*, not just demo features.

## Deliverables Checklist (all required for a valid submission)

- [ ] **Kaggle Writeup** — title, subtitle, analysis, ≤500 words (penalty risk if over)
- [ ] **Cover image** in Media Gallery (required to submit)
- [ ] **Video**, ≤3 min, published publicly on YouTube (no login required), linked in the writeup
- [ ] **Public Notebook** attached in Project Files (public, no login/paywall)
- [ ] **Public Project Link** — target a real live demo via the Expo/`react-native-web` build (no login required); fall back to a public GitHub repo with detailed setup instructions (optionally plus a TestFlight link) per the rules' explicit fallback if the web build can't carry the experience (non-negotiable — no private repos)

## Working Timeline (backward-planned from Aug 1 deadline)

Adjust once the idea is locked — this assumes part-time/evenings-and-weekends pace for two people.

- **Now – Jul 6 (before open):** Register both of you on Kaggle, confirm YouVersion Platform API + Gloo AI Studio API access. Scaffold the Expo repo, stand up the Vercel proxy skeleton. License and hosting are already decided (MIT, Vercel — see Open Decisions).
- **Jul 6 – Jul 12 (wk 1):** Spike both APIs independently (trivial call end-to-end for each) and confirm Expo/`react-native-web` parity for haptics/animation. Then build **Romans 7** (the flagship-priority-1 Gauntlet) end-to-end: loop mechanic, both APIs wired in, safety pass, guest mode. Ugly is fine; working is not optional.
- **Jul 13 – Jul 19 (wk 2):** Finish polishing Romans 7. Build **2 Samuel 12** (priority 2) end-to-end. If both are solid with days to spare, start Philippians 3 (priority 3) — otherwise hold it.
- **Jul 20 – Jul 26 (wk 3):** Stretch goals (Philippians 3, then Romans 3) only if 1 and 2 are done and polished. Draft the technical writeup. Storyboard and shoot a first cut of the video around whichever Gauntlets are actually finished.
- **Jul 27 – Jul 30 (wk 4):** Final video edit, writeup trimmed to ≤500 words, notebook + repo cleaned up and made public, cover image chosen.
- **Jul 31 (buffer day):** Full dry run of the submission package. Submit. Don't wait for the literal Aug 1 12:59 AM cutoff — leave a buffer for YouTube processing or Kaggle upload issues.

## Open Decisions

- [x] Frontier + concrete idea — The Exegetical Sandbox (see above)
- [x] Tech stack — React Native, Expo managed workflow; iPhone + iPad now, Apple TV as roadmap
- [x] OSS license — MIT (`../LICENSE`), copyright held by "Lanier X" (team name; app/product name is still TBD).
- [x] Hosting/backend — Vercel (free tier), one project for the `react-native-web` static export + serverless API proxy holding all secrets. See Backend & API Key Handling above.
- [x] Flagship Gauntlets — Romans 7:15–24, 2 Samuel 12:1–13, Philippians 3:4–9, Romans 3:21–26, in that build-priority order *(content owner: Justin)*
- [ ] Who owns which remaining workstream (API/backend integration, product/UX build, video production, writeup)

## Risks to Watch

- **One shot only** — no resubmission. Build in a real dry-run/rehearsal before the final submit.
- **Faked-for-the-demo tech** — code is reviewed; the rubric explicitly penalizes a demo that isn't backed by working code.
- **Scope vs. word/time limits** — a 500-word writeup and a 3-minute video cap how much idea we can respect. Prefer one sharp idea, deeply executed, over several shallow ones.
- **Theological content quality** — Gauntlet branches/insights are hand-authored by Justin, not Gloo-generated; still run each through the Gloo safety pass, and get a second pair of eyes on doctrine before it ships.
- **Uneven engineering lift across the four flagships** — Philippians 3 (drag/gesture physics + particle disintegration) and Romans 3 (puzzle-lock + custom text animation) are meaningfully harder builds than Romans 7 and 2 Samuel 12. Follow the 1→2→3→4 build priority; better to submit two flawless Gauntlets than four half-working ones.
- **Writeup/video overclaiming a generative engine** — don't imply Gloo auto-generates Gauntlets for arbitrary passages when the four shipped ones are hand-authored; keep that framed honestly as roadmap vision, not a built feature, to avoid an authenticity gap under code review.
- **Apple TV is a roadmap claim, not a build** — be explicit in the writeup/video that this is vision, not shipped, to avoid an authenticity gap if code is reviewed against the pitch.
- **Expo web parity** — confirm early (Week 1) that the haptic/animation feel survives on `react-native-web`; if it degrades badly, the live-demo plan shifts to the GitHub+TestFlight fallback and that decision needs to happen early, not in week 4.
- **Asset rights** — any music/imagery in the video must be original or properly licensed (public + binding submission).
- **Dependency licensing** — a GPL/AGPL or non-commercial-only dependency could complicate the OSI-license requirement if we win.
