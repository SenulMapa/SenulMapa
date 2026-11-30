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
