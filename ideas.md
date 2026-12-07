# Weekly project ideas

## Week of 2026-11-23

Mix: 2 extend (Hermes, qml-rice-dots) · 2 fresh (LMT Live, Decoy) · 1 wildcard (Agent Pager).
Timely: Metro bus is all over LK LinkedIn right now (new routes since Aug, GPS tracking rolling out); agent harnesses are the dev-tools story of the month.

### 1. Hermes, but it has a computer (extend: hermes-agent / personal Grok Bot)
- **Pitch:** Hermes stops being a Telegram bot and gets its own sandboxed Linux desktop: you text it, it drives a real screen.
- **Demo moment:** split screen. Left: iPhone sending "find the cheapest flight CMB→SIN in Jan and screenshot it". Right: the agent's VM desktop opening a browser, clicking, typing. Ends with the screenshot landing back in the chat.
- **Stack:** hermes-agent fork, Rakazo's computer-use loop ported as a Hermes tool, Xvfb + noVNC in a Docker container, Claude computer-use / any vision model behind the existing router, iMessage/Slack/Telegram front-ends.
- **Split:** Mon: VM container (Xvfb, noVNC, xdotool) · Tue: port the screenshot→action loop as a Hermes tool · Wed: model-agnostic wrapper + step budget · Thu: second front-end (Slack proxy you already have) · Fri: kill switch + per-task VM reset · Sat: record 3 real tasks · Sun: cut the reel.
- **Hard part:** model-agnostic computer use (coordinate systems differ per model) and a hard sandbox: throwaway VM per task, no host creds, live-watchable.
- **Scope:** real but tight. Cut the second front-end if the loop eats Wed.

### 2. Island for Linux (extend: qml-rice-dots)
- **Pitch:** A Dynamic Island for Hyprland that shows what your AI agents are doing: Claude Code progress, approvals, media, notifications, all one morphing pill.
- **Demo moment:** Claude Code running a task; the island grows into a progress strip, morphs into an "approve?" card, collapses to a ✓. Interrupt it mid-animation with a Spotify track change and it re-targets without a hitch.
- **Stack:** Quickshell/QML, your MotionValue primitive + a new spring solver, Claude Code hooks → Unix socket → Quickshell, MPRIS, notification daemon.
- **Split:** Mon: spring solver (critically damped, velocity-carrying) · Tue: persistent-node island shell, 3 states · Wed: Claude Code hooks → socket bridge · Thu: media + notifications · Fri: interruption polish at 60 Hz, frame-time graph · Sat: record on the 240 Hz monitor + T480 · Sun: reel.
- **Hard part:** velocity-preserving interruption: re-targeting a spring mid-flight across shape and size without a frame of discontinuity. That's the "optimise for continuity" thesis, made visible.
- **Scope:** very doable. The motion polish is the bottomless pit, so timebox it.

### 3. LMT Live: Metro buses, no signup (fresh)
- **Pitch:** Open the link, see every Colombo Metro bus moving live, tap a stop, get an ETA. No NIC, no account, no Google Maps bill.
- **Demo moment:** a Colombo map with buses gliding smoothly along their routes (interpolated, not jumping), tap a stop on Galle Rd, ETA card counts down, the bus arrives on screen.
- **Stack:** Bun + Hono on Cloudflare Workers polling the feed, Durable Object fan-out over WebSocket, MapLibre GL + free OSM/Protomaps tiles, PWA (Tanka energy).
- **Split:** Mon: confirm feed access/format first (GTFS-RT or reverse the LMT-GO API); if blocked, pivot to Decoy · Tue: Worker poller + normalise · Wed: map + smooth interpolation · Thu: snap-to-route + stop ETAs · Fri: PWA polish, share link · Sat: ride a bus, screen-record it live · Sun: reel.
- **Hard part:** ETAs from noisy, sparse GPS pings: map-matching to the route shape and learning segment speeds by time of day. Gliding buses that don't drive through buildings.
- **Scope:** riskiest data dependency of the five. Monday is go/no-go.

### 4. Decoy: anti-wallhack you can see working (fresh, security path)
- **Pitch:** A tiny multiplayer arena that proves your CS2 idea: the server only sends enemies you could plausibly see, and feeds ghost decoys to suspected cheaters.
- **Demo moment:** split screen. The honest player sees 1 enemy. The "cheater" running an ESP overlay sees 6 red boxes, 5 fake. They peek the wrong one and get flagged.
- **Stack:** top-down browser shooter (Canvas/Pixi) + authoritative Bun WebSocket server, grid raycast visibility, a deliberate "cheat client" that reads raw packets, decoy-movement model built from recorded real-player paths.
- **Split:** Mon: server tick loop + movement · Tue: line-of-sight culling · Wed: write the wallhack (yes, cheat yourself) · Thu: predictive peek window (send just before visible, so no pop-in) · Fri: decoys + "shot at a ghost" flagging · Sat: record the side-by-side · Sun: reel + post it to r/GlobalOffensive too.
- **Hard part:** peek prediction: send positions early enough that legit players never see pop-in at 100 ms ping, late enough that walls are useless. Plus decoys that move like humans.
- **Scope:** a week if the game stays ugly-on-purpose. Don't build a real shooter.

### 5. Agent Pager (wildcard, ESP32)
- **Pitch:** A pocket gadget that buzzes when Claude Code needs your approval. Press a physical button to allow or deny from across the room.
- **Demo moment:** walk away from the desk, the agent hits an `rm -rf` / deploy permission, the pager buzzes, OLED shows the command, click Deny, cut to the terminal saying denied. Real hardware hits different on LinkedIn.
- **Stack:** your ESP32 + 0.96" OLED + 4 buttons (pocket deck reborn), Claude Code PermissionRequest/Notification hooks → tiny Bun relay → MQTT or WebSocket to the ESP32, optional buzzer.
- **Split:** Mon: firmware (Wi-Fi, OLED, buttons) · Tue: hook script + relay · Wed: round trip working end to end · Thu: HMAC-signed approvals so nobody on uni Wi-Fi can approve your deploy · Fri: multi-session queue + 3D-printed/cardboard case · Sat: film it · Sun: reel.
- **Hard part:** making remote approval safe: signed, single-use, expiring tokens, and failing closed when the pager is offline.
- **Scope:** most fun-per-hour on this list. Hardware gremlins are the only risk.

## Week of 2026-11-30

Mix: 2 extend (ayinat, Nautix) · 2 fresh (Front Desk, Tarpit) · 1 wildcard (Electro Log).
Context: none of last week's list got built (both posts were fallbacks), OOP Spring Boot CW and Nautix are both live, and the first-dollar deadline is Dec 8. So this week leans smaller, and one idea doubles as a sales demo.

### 1. ayinat v0.1: Spotlight for your whole life, fully offline (extend: ayinat + qml-rice-dots)
- **Pitch:** Hit a key, type "that receipt from Keells last month" or "sunset on the Yashica roll", and the exact file or photo pops up. No cloud, ~4 MB idle.
- **Demo moment:** Wi-Fi visibly OFF in the bar. Super+Space, a Quickshell pill springs open, type a vague, human description, a photo thumbnail lands in under 200 ms. Cut to `ps` showing the daemon's RSS. "Your Mac can't do this offline."
- **Stack:** existing ayinat daemon (RRF fusion, SigLIP text tower, Qwen3 1.7B int4 router), Unix socket → Quickshell/QML launcher, inotify incremental indexer.
- **Split:** Mon: freeze the daemon API, index your real ~/Pictures + ~/Documents · Tue: Quickshell launcher pill + spring-open · Wed: result cards (image thumbs, file previews, open/reveal) · Thu: incremental indexing via inotify, no full re-scan · Fri: latency pass + a tiny eval (20 queries, hit@3) · Sat: daily-drive it, record · Sun: reel.
- **Hard part:** fusing CLIP-style image hits and text hits into one ranking that feels right for fuzzy human queries, at sub-200 ms on a T480, while idling near 0. The hit@3 number is your flex.
- **Scope:** most "done-able" of the five because the engine exists. Launcher polish is the time sink.

### 2. Nautix Twin: the fish tank that lives on your phone (extend: Nautix)
- **Pitch:** Unblock your stuck SDGP team by shipping the thing everyone can see: a live digital twin of the tank driven by a real ESP32, before the hardware is even final.
- **Demo moment:** drop an ice cube in a glass of water with the temp probe; on the phone, the 3D-ish tank tints blue, temp graph dips live, alert slides in: "Temp dropped 3°C, heater on." Then pull the USB cable: "Power lost, last seen 4s ago."
- **Stack:** ESP32 + DS18B20 temp probe (+ cheap water-level sensor), MQTT over Wi-Fi, small Bun/Hono relay (or the team's backend if it exists), your Figma screens turned into a PWA/React Native screen with an animated tank.
- **Split:** Mon: firmware + MQTT publish · Tue: relay + last-will "power lost" detection · Wed: live tank UI from your Figma frames · Thu: alert rules (temp, level, offline) · Fri: hand the team the API contract + a 1-page README · Sat: film the ice cube test · Sun: reel.
- **Hard part:** honest offline detection and alerting (MQTT last-will, heartbeat, no flapping alerts) on flaky campus Wi-Fi. Plus it gets the team moving: show it in the cafeteria on Monday.
- **Scope:** very doable, and it counts for uni. Stay in your lane on report sections, this is a prototype, not someone else's backend.

### 3. Front Desk: a WhatsApp receptionist that books while you sleep (fresh, money)
- **Pitch:** A 24/7 AI receptionist for one niche (pick: dental clinic, salon or tuition class in Colombo) that answers in Sinhala/Singlish/English and books real slots.
- **Demo moment:** 2:13 AM on the phone clock. Customer texts "machan, can I come tmrw evening for a cleaning?" in Singlish. Reply comes back with 2 slots, they tap one, and on the split screen the clinic's Google Calendar gets the booking live. End card: "Built in 5 evenings. DM if you run a clinic."
- **Stack:** WhatsApp Cloud API (test number), hermes-agent fork as the brain, Google Calendar API, a per-business config (hours, services, prices, FAQs), simple owner dashboard.
- **Split:** Mon: choose the niche (30-min recon) + WhatsApp test number + webhook · Tue: booking tool against Calendar with slot locking · Wed: Sinhala/Singlish handling + FAQ grounding · Thu: human handoff ("let me get the doctor") + owner dashboard · Fri: red-team it (double bookings, prompt injection, "give me a discount") · Sat: record the 2 AM flow · Sun: reel + DM it to 10 real businesses.
- **Hard part:** never double-booking and never inventing prices: tool-gated answers only, slot locks, and graceful handoff when the bot isn't sure. Code-switched Singlish is the moat.
- **Scope:** tight but it's literally your agent-maintainer offer turned into a demo, and the post is a sales pitch. Best money-per-hour on the list before Dec 8 (still not a guaranteed first dollar).

### 4. Tarpit: watch real hackers attack a box you own, live (fresh, security path)
- **Pitch:** Spin up a cheap VPS honeypot and a live dashboard where an LLM narrates what each attacker is trying, in plain English, as it happens.
- **Demo moment:** a map with attack lines lighting up within minutes of going online. Click one: "IP from somewhere tried 412 passwords, got in (on purpose), ran `uname -a`, tried to download a crypto miner, got stuck in your fake shell." Counter in the corner: "attacks since I posted this: 1,284."
- **Stack:** Cowrie SSH/Telnet honeypot on a $4-5 VPS (isolated, nothing real on it), log shipper → Cloudflare Worker + D1, MapLibre + GeoIP, LLM summariser that clusters sessions into "playbooks".
- **Split:** Mon: VPS + Cowrie, hardened real SSH on another port · Tue: ship logs to D1 · Wed: live map + session list · Thu: LLM session narration + clustering ("this is the same botnet as yesterday") · Fri: download sandboxing (store hashes, never execute) + VirusTotal hash lookups · Sat: let it soak 24h, record · Sun: reel + a write-up of the top 3 playbooks.
- **Hard part:** keeping it actually safe (malware captured but never run, egress locked down so your box can't be used to attack others) and turning thousands of noisy sessions into a handful of readable attacker stories.
- **Scope:** very postable, very doable. Cyber recruiters eat this up, it's portfolio for the WSO2/Cisco applications too.

### 5. Electro Log: a light meter + shot logger for the Yashica (wildcard, iOS-without-a-Mac)
- **Pitch:** An iPhone app that meters light like a pro meter, tells you the Yashica Electro 35 setting, logs every frame with location, then auto-matches your lab scans to the log.
- **Demo moment:** point the phone at a scene, an analog needle swings and settles on "f/5.6 · 1/125", tap to log frame 14. Cut to: scans arrive from the lab, drag the folder in, each photo snaps to its logged frame with the exact settings and the map pin. Film nerds will share it.
- **Stack:** SwiftUI + AVFoundation exposure readings, your Linux-only CI pipeline (Hermes Native trick) to build/sign, SwiftData, scan matching by order + timestamps + image similarity.
- **Split:** Mon: camera feed + EV calculation · Tue: map EV to Electro 35 aperture-priority behavior (it's AE, so show expected shutter) · Wed: needle UI with springy motion · Thu: frame logging + roll management · Fri: scan import + matching · Sat: shoot a roll (or use your last one), film it · Sun: reel.
- **Hard part:** calibrating phone camera exposure against a real meter (ISO/EV offset per device), and doing it all without owning a Mac.
- **Scope:** fun, but the CI loop makes iteration slow. Pick this only if you want a vibes week.

**Honest pick for this week:** #3 if the money goal is priority (it's the only one that can turn into a client), #2 if Nautix needs saving, #1 or #4 if you just want the cleanest LinkedIn reel. Don't try two with OOP CW live.

## Week of 2026-12-07

Mix: 2 extend (Gruv, the reel engine) · 2 fresh (Scam Check, Smoke Map) · 1 wildcard (Air Deck).
Context: OOP lab exam is done (Dec 4), so the evenings are freer. The console-memory research post (Dec 3) got 23 reach; the two breakout posts were both Sri Lanka money infra (Gruv 633, Stripe/PayPal 426), so #1 aims straight at that. Timely: LankaQR merchant fees are waived under Rs 5,000 (since Apr 2026, national cash-lite push), and SL-UDI digital ID is slated for end of 2026. Note: OpenViking was disconnected for this run, so context came from memory + the repo.

### 1. Gruv Scan: point at any LankaQR, know where your money went (extend: Gruv)
- **Pitch:** Sri Lanka still has no open banking, so Gruv reads the one thing every shop already has: the LankaQR sticker. Scan before you pay in your bank app, and Gruv logs the merchant, category and amount by itself.
- **Demo moment:** phone pointed at a real kade's QR sticker. The raw payload string (`000201010212...`) appears, then its fields fly out into a clean card: merchant name, city, category "Groceries", MCC 5411. Type Rs 840, it slides into a weekly spend ring. That's the `morph` scene, for real.
- **Stack:** Gruv PWA (or a tiny new PWA with Gruv's palette), `BarcodeDetector` / zxing-wasm camera scan, an EMVCo TLV parser in TS, an MCC→category table, Supabase for the ledger, Cloudflare Pages.
- **Split:** Mon: scan + raw payload on screen · Tue: EMVCo TLV parser + CRC16 check (reject tampered or fake QRs) · Wed: MCC→category map + merchant memory ("Keells again") · Thu: amount entry + weekly ring UI · Fri: offline-first queue + sync · Sat: scan 15 real shop stickers around Colombo, film it · Sun: reel.
- **Hard part:** a spec-correct EMVCo parser that validates the CRC and flags a QR sticker someone pasted over the real one (QR swap scams are a real thing). That's a security flex inside a money app.
- **Scope:** very doable, and it's the exact topic band that got your biggest reach. Don't touch real payments. It's a ledger, not a wallet.

### 2. Reelsmith: paste a repo URL, get a launch reel (extend: the launch-reels engine)
- **Pitch:** The engine that cuts your LinkedIn reels becomes a tool anyone can use. Paste a GitHub link, and 90 seconds later a keynote-style 25s reel plays.
- **Demo moment:** screen-record it end to end: paste `github.com/SenulMapa/TankaPWA`, a progress strip ticks "reading README → picking 3 screenshots → writing beats → rendering", then the finished reel plays full-screen. Meta and very shareable: the reel for this post is made by the thing in the post.
- **Stack:** existing `tools/reel.py` (looks, scenes, score), an LLM pass that turns README + repo images into a `spec.json`, Bun/Hono API, a queue worker on your desktop (RTX 5060 for ffmpeg), a simple web front end.
- **Split:** Mon: spec schema hardening + validation · Tue: repo → spec generator (beats, copy rule: "every line a reason to care") · Wed: screenshot picker (rank README images, crop to UI detail rects) · Thu: job queue + progress events · Fri: run it on 5 strangers' repos, fix what breaks · Sat: record · Sun: reel (made by Reelsmith, obviously).
- **Hard part:** automated taste. Picking the one UI detail worth punching into and writing hooks that aren't feature-list filler. Ship a small eval: 5 repos, compare against your hand-tuned specs.
- **Scope:** the renderer exists, so the week is all about the generator. Keep it single-user; no auth, no billing.

### 3. Scam Check: forward a sketchy SMS, get a verdict in Sinhala or English (fresh, security path)
- **Pitch:** Forward that "your parcel is held, pay Rs 150" or "BOC account suspended" text to a WhatsApp number. It opens the link in a throwaway sandbox, screenshots where it really goes, and tells you in plain Sinhala or English if it's a scam.
- **Demo moment:** split screen. Left: a real-looking fake courier SMS forwarded to the bot. Right: a headless browser in a sandbox follows 3 redirects and lands on a fake bank login. The bot replies with a red card: "SCAM: fake Sampath login, registered 2 days ago", plus the screenshot. Your mum can use it.
- **Stack:** WhatsApp Cloud API test number (or a Telegram bot to start), Bun worker, Playwright in a locked-down container (no creds, egress-only, throwaway per check), WHOIS/domain age + Safe Browsing/URLhaus lookups, LLM verdict grounded on those signals.
- **Split:** Mon: bot webhook + link extraction · Tue: sandboxed detonation (redirect chain, final URL, screenshot) · Wed: signals (domain age, lookalike brand check vs real SL bank/courier domains, threat feeds) · Thu: verdict + Sinhala/English/Singlish replies · Fri: red-team it with 20 real scam texts (collect from friends/family/Reddit r/srilanka) · Sat: record · Sun: reel.
- **Hard part:** detonating hostile links safely (fresh container per URL, no cookies, timeouts, never download/execute) and a verdict that cites real evidence instead of LLM vibes. Lookalike-domain detection for `sampath-bank-lk.top`-style tricks.
- **Scope:** doable, very SL-everyday, and it's portfolio for the WSO2/Cisco security applications. Ignore voice/images this week.

### 4. Smoke Map: your CS2 demos, turned into a 2D replay that roasts you (fresh)
- **Pitch:** Drop a CS2 `.dem` file in, watch a top-down radar replay of the round, plus a heatmap of exactly where you keep dying and an AI coach note on why.
- **Demo moment:** a Mirage radar with 10 dots moving in real time, smoke circles blooming where they landed, kill lines snapping across. Then flip to "your deaths, last 5 matches": a red cluster at A ramp and one line: "You peek ramp without flash 7/9 times."
- **Stack:** `demoparser2` (Python/Rust) to pull ticks, positions and grenades, a Bun API, Canvas/Pixi radar renderer with map coordinate transforms, DuckDB for multi-match stats, LLM coach that only reasons over computed stats.
- **Split:** Mon: parse your own demo, dump positions per tick · Tue: world→radar coordinate transform for 2-3 maps · Wed: smooth 2D playback + nades + kill feed · Thu: multi-demo death heatmap + peek stats · Fri: coach notes from stats (no hallucinated advice) · Sat: record with your own matches · Sun: reel.
- **Hard part:** smooth playback from sparse ticks (interpolation, scrub at 64-tick without jank) and turning raw events into a habit worth fixing. Huge for the "pro SL team" dream: show it to SL team captains.
- **Scope:** comfortable. Stick to 2-3 maps.

### 5. Air Deck: DJ with your hands in the air, in the browser (wildcard)
- **Pitch:** A webcam DJ deck: raise a hand to sweep the filter, pinch to loop, clap to drop. Tracks get split into stems first, so you can pull the vocals out mid-song.
- **Demo moment:** you in a dark room lit by the screen, a track playing. Left hand rises, the filter opens on a visible waveform, right-hand pinch kills the drums, both hands down, silence, then clap and the drop hits. Pure reel energy, no explaining needed.
- **Stack:** MediaPipe Hands (in-browser), WebAudio + AudioWorklet for the filter/loop engine, Demucs run offline on your RTX 5060 to pre-split stems, a small PWA UI with a glowing waveform.
- **Split:** Mon: Demucs pipeline, split 3 tracks · Tue: WebAudio stem player, synced, with a filter + loop · Wed: hand tracking → controls · Thu: gesture smoothing + "clap = drop" detection · Fri: the visuals (waveform, hand trails) · Sat: film a 60s set · Sun: reel.
- **Hard part:** latency and jitter. Gestures need to feel tight (<50 ms from hand to sound), which means One-Euro filtering on landmarks and all audio scheduling inside the AudioWorklet, not the main thread.
- **Scope:** fun-per-hour king. Use tracks you have rights to, or your own edits, for the reel's audio.

**Honest pick for this week:** #1 Gruv Scan. It's the only one that hits the "Sri Lanka money" lever that already gave you 10x reach, and it's done-able in 5 evenings. #3 if you want the security portfolio piece, #5 if you just want a banger reel. Don't stack two.
