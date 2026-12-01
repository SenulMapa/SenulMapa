# Engagement log (shared by the build + research autopilots)

Source: Buffer `list_posts` (LinkedIn channel, includeMetrics). Times in Asia/Colombo. Metrics lag ~24h;
posts < 2 days old are marked *incomplete*. Last pulled: 2026-12-01 14:15 (+05:30), metrics updated 2026-12-01 02:36 (+05:30).

## Metrics table

| date | type | day / time | topic | hook style | media | link in body | tags | CTA q | impr | reach | react | comm | ER% | video views | watch min | viewers | watch s/viewer |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-01 | build | Tue 19:30 | TANI agent platform via its pre-open-source red-team audit (fallback, new) | number + stakes ("3 rounds of red-team review. 65 issues.") | keynote reel 25s | **no URL** ("Repo: SenulMapa/tani on GitHub") | 4 | yes (open, "bug no test could catch") | *scheduled* | | | | | | | | |
| 2026-11-30 | research | Mon 15:00 | how Sri Lankan builders get paid (Stripe/PayPal) *incomplete (~1d)* | contrast fact ("SL still isn't on Stripe's list... But Stripe can now send money to SL") | none | source line, no URL | 4 | yes | 167 | 107 | 1 | 0 | 0.60 | - | - | - | - |
| 2026-11-27 | build | Fri 19:30 | Reflow A-Level study planner (fallback, new) | problem statement ("Most A-Level study timetables are guesses.") | poster carousel 10p | yes, end | 3 | yes (open "what did your timetable miss") | 66 | 38 | 1 | 0 | 1.52 | - | - | - | - |
| 2026-11-26 | research | Thu 19:30 | Sinhala vs Singlish in open LLMs (IIT paper) | relatable SL fact ("Most Sri Lankans don't type Sinhala in Sinhala.") | none | source line, no URL | 4 | yes | 220 | 154 | 2 | 1 | 1.36 | - | - | - | - |
| 2026-11-25 | research | Wed 19:30 | lean Linux browser / engine choice | personal intent ("I wanted to build a lean browser") | none | source line, no URL | 3 | yes | 76 | 52 | 0 | 0 | 0.00 | - | - | - | - |
| 2026-11-24 | build | Tue 22:00 | Hermes Native: iOS app built on Linux (fallback, new) | contrarian ("You need a Mac to ship an iOS app.") | terminal reel 24s | yes, end | 3 | yes (either/or) | 79 | 40 | 2 | 2 | 5.06 | 21 | 2.38 | 17 | ~8 |
| 2026-11-20 | build | Fri 19:30 | Tanka + Jedach Fuel API (fallback; same project already posted twice in March) | contrast ("Three apps. Zero shared data.") | keynote reel 27s | yes, end | 3 | yes | 57 | 26 | 1 | 1 | 3.51 | 20 | 8.50 | 11 | ~46 |
| 2026-11-17 | build | Tue 22:00 | Gruv finance app (fallback, never posted before) | contrarian fact ("SL doesn't have open banking") | keynote reel 28s | yes, end | 3 | yes (open "what's missing") | 1084 | 628 | 19 | 5 | 2.21 | 355 | 97.7 | 333 | ~18 |
| 2026-05-01 | legacy | Fri 13:01 | digital identity / e-signature rabbit hole | story question | image | no | 15 | yes | 177 | 83 | 4 | 0 | 2.26 | - | - | - | - |
| 2026-04-08 | legacy | Wed 23:17 | LinkedIn Learning cert | auto | none | yes | 1 | no | 141 | 71 | 6 | 1 | 4.96 | - | - | - | - |
| 2026-04-08 | legacy | Wed 22:53 | LinkedIn Learning cert | auto | none | yes | 1 | no | 106 | 56 | 6 | 1 | 6.60 | - | - | - | - |
| 2026-03-19 | legacy | Thu 22:02 | Tanka launch announcement | "Tomorrow I'm open sourcing" | none | yes, 2 links | 15 | no | 35 | 11 | 1 | 0 | 2.86 | - | - | - | - |
| 2026-03-18 | legacy | Wed 23:12 | Jedach Fuel API overnight build | "I spent tonight building" | none | yes, 2 links | 0 | no | 305 | 159 | 4 | 1 | 1.64 | - | - | - | - |
| 2026-02-28 | legacy | Sat 12:29 | first CTF, 20th place | all-caps win | none | no | 0 | no | 189 | 103 | 9 | 0 | 4.76 | - | - | - | - |
| 2026-02-28 | legacy | Sat 11:31 | "AI is not here to replace SWEs" essay | all-caps opinion | none | yes | 19 | no | 323 | 219 | 1 | 0 | 0.31 | - | - | - | - |
| 2026-01-08 | legacy | Thu 23:12 | free Opal quiz tool | "I've been experimenting" | none | yes | 7 | no | 413 | 221 | 6 | 3 | 2.18 | - | - | - | - |


## Current best-known patterns (early signals; n = 5 autopilot build posts + 4 research posts)
- **Gruv is still the lone outlier** (628 reach). Every other build post: 26-40 reach. Timing (Hermes) and format (Reflow carousel) are both now ruled out as the main driver.
- **New strongest signal: research posts out-reach build posts 2-4x** (52 / 107 / 154 vs 26 / 38 / 40). Two differences run together:
  (a) research posts have **no URL in the body**; every post-Gruv build post had an lnkd.in link at the end;
  (b) research topics are broad / Sri Lanka-wide (Sinhala typing 154, getting paid 107) vs niche dev projects.
  The niche research post (Linux browser, 52) still beat every post-Gruv build post, which points at (a) at least partly. Testing (a) now.
- **Broad / everyday-Sri-Lanka framing still looks like the second lever** (Gruv, Sinhala, Stripe = the top 3 non-legacy posts).
- **Comments follow specific, open questions** (Gruv 5, Hermes 2). Either/or got 2 on Hermes after the late metric update, so it's not dead; keep CTAs specific and personal.
- **Reels: watch s/viewer** keynote 18-46s vs terminal ~8s (n=1 for terminal). Keynote is the better-proven look; this post uses it.
- Reels and carousels don't buy distribution on their own (build media posts 26-40 reach vs text-only research 52-154).
- Hashtag soup (15-19 tags) never helped (legacy). 3-4 tags is fine.

## Experiments
| post | variable changed (vs current best = Gruv) | hypothesis | result |
|---|---|---|---|
| 2026-11-24 hermes-native | **Posting slot back to Tue 22:00** (Gruv's slot, vs Tanka's Fri 19:30). Held constant: never-posted project, reel, link at end, 3 tags, specific either/or CTA. Unavoidable confound: playbook look rotation (terminal look instead of keynote). | If Tanka's collapse was mainly topic fatigue/timing, a fresh topic at Gruv's slot should land in the Gruv range (>=300 impr, >=150 reach). If it lands near Tanka (<100), the drop is something else (e.g. reach throttling after 2 posts in 3 days, or the account's baseline is ~150 and Gruv was the outlier). | **Not confirmed.** 55 impr / 26 reach / 0 comments, same as Tanka. Slot is not the driver; the baseline is ~50-140 and Gruv was the outlier. Next suspect: topic breadth (niche dev infra vs everyday problem) and format. |
| 2026-11-27 reflow | **Format: LinkedIn document carousel (10 pages, poster look) instead of a reel.** Held constant: never-posted project, link at end, 3 tags, Gruv-style open "what's missing" CTA, problem-first hook. Deliberate topic choice (not the experiment variable): a relatable everyday problem (study timetables) over niche infra (TANI), applying the leading hypothesis. Time back to the playbook default Fri 19:30 (timing ruled out as a driver). | Carousels earn swipes (dwell) that LinkedIn rewards. If this beats the last two build reels clearly (>=100 impr or >=50 reach) and gets >=1 comment, the static carousel + relatable topic combo is worth repeating. If it lands at ~25 reach, format isn't the lever and the account just needs more first-hour engagement (Senul replying/commenting early). | **Not confirmed.** 66 impr / 38 reach / 0 comments: same band as the reels (26-40). Format is not the lever. Relatable topic alone didn't lift it either. |
| 2026-12-01 tani | **No URL in the body** ("Repo: SenulMapa/tani on GitHub" as plain text; the URL lives only on the reel's end card). Held constant: never-posted project, keynote reel (best watch time), Tue 19:30, open specific CTA, 4 tags, problem-first hook. Topic is niche-ish (agent infra) but framed as a security story (broad appeal: "bugs no test could catch"). | Every post-Gruv build post had an lnkd.in link and sat at 26-40 reach; every research post had no URL and reached 52-154. If link removal is the lever, this lands >=60 reach (above every post-Gruv build post). If it stays <=40, the gap is topic breadth, not the link, and next build post should pick the broadest SL-everyday topic available while keeping the link. | grade next run |

## Next ideas to test (one at a time)
- Link out of body ("repo on my profile") vs link at end.
- Hook: number-first ("16 hours.") vs contrarian fact.
- Keynote vs poster vs terminal reel looks (watch s/viewer), once there are 2+ posts per look.
- Hook: personal story first line ("I built this for my own exams") vs problem statement.
- TANI (next fallback) framed as an everyday problem, not an architecture diagram.
