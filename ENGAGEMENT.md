# Engagement log (shared by the build + research autopilots)

Source: Buffer `list_posts` (LinkedIn channel, includeMetrics). Times in Asia/Colombo. Metrics lag ~24h;
posts < 2 days old are marked *incomplete*. Last pulled: 2026-12-04 14:15 (+05:30), metrics updated 2026-12-04 02:39 (+05:30).

## Metrics table

| date | type | day / time | topic | hook style | media | link in body | tags | CTA q | impr | reach | react | comm | ER% | video views | watch min | viewers | watch s/viewer |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 | build | Fri 19:30 | qml-rice Hyprland desktop: 120Hz-at-60 spring bug + this week's installer snapshot (week) | bug story + number ("My 120 Hz monitor was animating at 60.") | poster reel 25s (first poster video) | yes, end (plain github.com) | 3 | yes (open, "bug you only found once you measured") | *scheduled* | | | | | | | | |
| 2026-12-03 | research | Thu 15:00 | console unified memory vs PC VRAM *incomplete (~1d)* | contrast fact ("Consoles have one pool of memory. Your gaming PC has two.") | none | source line, no URL | 4 | yes | 30 | 23 | 0 | 0 | 0.00 | - | - | - | - |
| 2026-12-02 | research | Wed 19:30 | LMT bus open data / GTFS | contrast fact (official app vs community feed) | none | source line, no URL | 4 | yes | 62 | 34 | 0 | 0 | 0.00 | - | - | - | - |
| 2026-12-01 | build | Tue 19:30 | TANI agent platform via its red-team audit (fallback) | number + stakes ("3 rounds of red-team review. 65 issues.") | keynote reel 25s | **no URL** (repo name as text) | 4 | yes | 52 | 35 | 0 | 0 | 0.00 | 21 | 11.47 | 20 | ~34 |
| 2026-11-30 | research | Mon 15:00 | how Sri Lankan builders get paid (Stripe/PayPal) | contrast fact ("SL still isn't on Stripe's list... But Stripe can now send money to SL") | none | source line, no URL | 4 | yes | **643** | **426** | 3 | 1 | 0.62 | - | - | - | - |
| 2026-11-27 | build | Fri 19:30 | Reflow A-Level study planner (fallback) | problem statement | poster carousel 10p | yes, end | 3 | yes | 84 | 50 | 2 | 0 | 2.38 | - | - | - | - |
| 2026-11-26 | research | Thu 19:30 | Sinhala vs Singlish in open LLMs | relatable SL fact | none | source line, no URL | 4 | yes | 238 | 170 | 2 | 1 | 1.26 | - | - | - | - |
| 2026-11-25 | research | Wed 19:30 | lean Linux browser / engine choice | personal intent | none | source line, no URL | 3 | yes | 79 | 55 | 0 | 0 | 0.00 | - | - | - | - |
| 2026-11-24 | build | Tue 22:00 | Hermes Native: iOS app built on Linux (fallback) | contrarian ("You need a Mac to ship an iOS app.") | terminal reel 24s | yes, end | 3 | yes (either/or) | 89 | 49 | 2 | 2 | 4.49 | 24 | 2.67 | 20 | ~8 |
| 2026-11-20 | build | Fri 19:30 | Tanka + Jedach Fuel API (fallback; repeat topic) | contrast ("Three apps. Zero shared data.") | keynote reel 27s | yes, end | 3 | yes | 61 | 29 | 1 | 1 | 3.28 | 21 | 8.56 | 12 | ~43 |
| 2026-11-17 | build | Tue 22:00 | Gruv finance app (fallback) | contrarian fact ("SL doesn't have open banking") | keynote reel 28s | yes, end | 3 | yes (open "what's missing") | **1090** | **633** | 19 | 5 | 2.20 | 357 | 97.9 | 335 | ~18 |
| 2026-05-01 | legacy | Fri 13:01 | digital identity / e-signature rabbit hole | story question | image | no | 15 | yes | 177 | 83 | 4 | 0 | 2.26 | - | - | - | - |
| 2026-04-08 | legacy | Wed 23:17 | LinkedIn Learning cert | auto | none | yes | 1 | no | 141 | 71 | 6 | 1 | 4.96 | - | - | - | - |
| 2026-04-08 | legacy | Wed 22:53 | LinkedIn Learning cert | auto | none | yes | 1 | no | 106 | 56 | 6 | 1 | 6.60 | - | - | - | - |
| 2026-03-19 | legacy | Thu 22:02 | Tanka launch announcement | "Tomorrow I'm open sourcing" | none | yes, 2 links | 15 | no | 35 | 11 | 1 | 0 | 2.86 | - | - | - | - |
| 2026-03-18 | legacy | Wed 23:12 | Jedach Fuel API overnight build | "I spent tonight building" | none | yes, 2 links | 0 | no | 305 | 159 | 4 | 1 | 1.64 | - | - | - | - |
| 2026-02-28 | legacy | Sat 12:29 | first CTF, 20th place | all-caps win | none | no | 0 | no | 189 | 103 | 9 | 0 | 4.76 | - | - | - | - |
| 2026-02-28 | legacy | Sat 11:31 | "AI is not here to replace SWEs" essay | all-caps opinion | none | yes | 19 | no | 323 | 219 | 1 | 0 | 0.31 | - | - | - | - |
| 2026-01-08 | legacy | Thu 23:12 | free Opal quiz tool | "I've been experimenting" | none | yes | 7 | no | 413 | 221 | 6 | 3 | 2.18 | - | - | - | - |


## Current best-known patterns (early signals; n = 6 autopilot build posts + 6 research posts)
- **The two breakouts share one thing: Sri Lanka money infrastructure.** Gruv (no open banking, 633 reach) and Stripe/PayPal (426) are 3-12x everything else. Both open with "Sri Lanka doesn't have X" about money. Next tier: Sinhala/Singlish (170), also everyday-SL. This is now the strongest, most repeatable signal (n=2 breakouts, both money).
- **Research vs build is NOT the lever by itself.** Research posts on niche/dev topics (Linux browser 55, LMT GTFS 34, console memory 23*) sit in the same 25-55 band as build posts. Topic breadth explains the gap, format/type doesn't.
- **Link in body: ruled out as the main driver.** TANI (no URL) 35 reach vs Reflow (link) 50, Hermes (link) 49. Keep the link at the end, it's fine.
- **Timing ruled out** (Tue 22:00 vs Fri 19:30 vs Mon 15:00 all produced both hits and misses).
- **Format ruled out as a distribution lever** (reel / carousel / text all land 25-55 on niche topics).
- **Reel watch time per viewer:** keynote 18-43s (n=3), terminal ~8s (n=1). Watch time doesn't seem to buy reach, but keynote clearly holds viewers better. Poster video untested until 2026-12-04.
- **Comments follow specific, personal questions** (Gruv 5, Hermes 2). Zero-comment posts tend to be the niche ones, whatever the CTA.
- Hashtag soup (15-19 tags) never helped (legacy). 3-4 tags is fine.
- Implication for build posts: when an honest SL-everyday / money-adjacent project is available, it should win the topic choice. Most remaining build material is dev-niche, so the levers left to test are hook craft and reel opening.

## Experiments
| post | variable changed (vs current best) | hypothesis | result |
|---|---|---|---|
| 2026-11-24 hermes-native | Posting slot back to Tue 22:00 (Gruv's slot). | If Tanka's drop was timing, a fresh topic at Gruv's slot lands >=150 reach. | **Not confirmed.** 49 reach. Slot is not the driver. |
| 2026-11-27 reflow | Format: 10-page document carousel instead of a reel. | Carousel swipes lift it to >=50 reach and >=1 comment. | **Not confirmed (borderline).** 50 reach, 0 comments: same band as reels. Format is not the lever. |
| 2026-12-01 tani | No URL in the body (repo name as plain text). | If link removal is the lever, >=60 reach. | **Not confirmed.** 52 impr / 35 reach / 0 reactions / 0 comments, below the linked Reflow (50) and Hermes (49). Watch time was good (~34 s/viewer on a 25s reel). Link is not the lever; topic breadth is. |
| 2026-12-04 qml-rice | **Hook: concrete bug story with a number** ("My 120 Hz monitor was animating at 60." + "It took a frame-timing harness to prove it.") instead of a problem-statement / contrarian-claim hook. Held: link at end, 3 tags, Fri 19:30, specific open CTA, ~230 words. Forced confound: look rotation (first **poster-look video**). Topic is niche (Linux ricing), chosen because it is this week's real work. | A curiosity-gap bug hook beats the niche build band (25-50 reach). If it gets **>=60 reach or >=1 comment**, bug-story hooks are worth keeping for niche dev topics. If it lands <=40, niche topics are capped regardless of hook, and build topic choice should lean harder on SL-everyday projects. Secondary: poster-video watch s/viewer vs keynote (18-43s) and terminal (~8s). | grade next run |

## Next ideas to test (one at a time)
- An honest SL-everyday / money-adjacent build topic as soon as one exists (strongest lever; e.g. the Monday ideas' WhatsApp receptionist or a payments tool if he builds it).
- Hook: "Sri Lanka doesn't have X" framing applied to a build post where it's true.
- Keynote vs poster vs terminal watch time, once there are 2+ posts per look.
- Hook: personal story first line ("I built this for my own exams") vs problem statement.
