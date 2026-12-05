# FlipOS — Prompt Pack

> CORRECTION Dec 5, 2026: the hardware is the 2026 Anbernic RG SP (3.4" 720x480 3:2, no sticks), not the RG35XX SP — owner confirmed by photo. Names below were corrected. The KNULLI-fork premise is parked (check done Nov 23, see the v2 draft); this pack is kept as the v1 record. USB-C and lid-wake details in §1 are unverified for the RG SP — see the corrected Hardware section in the v2 draft.

Bespoke OS for the RG SP (2026) ("the Flip"). This file is the ready-to-use prompt material for the Fable + subagent build. Prepared Nov 18, 2026; the build run itself waits for the Dell stopgap laptop (ETA Nov 23–30, 2026).

## 1. Project brief (paste into any agent's context)

**What it is:** A bespoke version of KNULLI for the Anbernic RG SP (2026), focused on emulation and multimedia from local files, with a library of original cloned games that are free of copyright. Spotify or YouTube players are stretch goals only — the phone/tablet/laptop will always supersede the Flip for streaming.

**Hardware (do not assume otherwise):**
- Anbernic RG SP (2026), Allwinner H700 (quad-core Cortex-A53, 1.5 GHz), Mali-G31 MP2, 1 GB LPDDR4 RAM.
- 3.4" IPS display, 720×480 (3:2). Mini-HDMI out (video only; the Flip's own screen is 480p, so HDMI output is upscaled 480p).
- USB-C ports: **TO VERIFY on the RG SP** — the "charging only, no OTG" detail came from the RG35XX SP; the RG SP lists a USB/OTG port, so verify on the device before assuming.
- Built-in WiFi (5GHz confirmed); OTA updates work natively. No dongle needed.
- Lid: closing triggers sleep on KNULLI; the RG SP hardware has a Hall sensor, so lid-wake is possible — wake behaviour under KNULLI/muOS is to confirm on the device, not assumed.
- Two microSD slots: TF1 (OS), TF2 (games). OS is KNULLI Scarab on 64GB → TF1; games on 256GB → TF2, exFAT. muOS BEANS is the fallback OS.

**Scope:**
- Core: fork KNULLI (not from-zero), customize/modernize it for the Flip. Emulation + local multimedia (music, video, audiobooks from local files).
- Game library: original clones of beloved games, Atari 2600 to Sega Genesis era only — 8/16-bit 2D, nothing higher than 32-bit. Start with ONE small game to prove the pipeline.
- Game format: the clones are **homebrew ROMs** (.nes, .md, .gb, etc.) built with open toolchains (cc65 for NES, SGDK for Genesis, GBDK for Game Boy). They run on existing emulators — including the Flip's KNULLI today, with no bespoke OS required. FlipOS is the curated home for them, not a prerequisite. The ROM format creates no copyright issue: a ROM is just a container, and homebrew ROMs are original creations with entirely new code and art. The 8/16-bit era fits perfectly because those systems need no BIOS.
- Stretch: Spotify player (librespot/spotifyd; Premium account exists), YouTube player (MustardTube port from muOS; KNULLI ships MPV). No DRM services (Prime/Netflix/Disney+ need Widevine — impossible here).
- Lid "music mode": a setting or button press that blocks lid-sleep so the Flip stays awake lid-closed with the screen off; wake stays as-is (power button only).
- XREAL glasses: work via mini-HDMI + a powered third-party HDMI-to-USB-C adapter (~$24–40). Fine for pixel-art games; soft for video. Not a build requirement.
- Josh is the playtester.

## 2. Legal guardrails — BINDING on every agent in this project

These rules are not suggestions. Any agent that cannot follow them must stop and say so.

### Copyright vs. trademark — two different tests

- **Copyright** asks: did you copy the original's *expression* — the art, music, level design, code, story? It does not matter whether consumers know it is a copy. A clone clearly labeled as a clone still infringes if it copies expression.
- **Trademark** asks: would a consumer be confused about *whose product this is*? This is the "can they tell the difference" test — it applies to names, logos, and character designs used as brand identifiers.
- A clone must pass BOTH tests.

### Clone rules

1. **Clone the genre and the mechanics, never the game.** Original art, original music, original names, original level design, original characters. No sprites, music, level layouts, or character designs copied from any original.
2. **Never use the original's name, logo, or character names** — not in the game, not in marketing, not in filenames the user sees.
3. **Do not copy the look and feel.** Precedent: Tetris Holding v. Xio (2012) — a clone lost in court for copying the look and feel (piece shapes, colors, playfield dimensions), even though it was clearly labeled as a different game and the rules themselves are not copyrightable.
4. **Do not copy distinctive patented mechanics.** Precedent: Nintendo sued Palworld (filed Sept 2024, Tokyo District Court, still pending as of Nov 2026) on *patents* covering specific mechanics — catching a creature by throwing a ball at it — not on copyright. Pocketpair had to change the mechanic. Generic genre mechanics (run, jump, shoot, collect) are safe; a mechanic that is the signature of one specific game is not.
5. **When in doubt, make it more different.** If an agent is unsure whether a design is too close to an original, the answer is to change it until no one would ever think it is the original.
6. **No copyrighted ROMs anywhere in the build.** The OS plays ROMs the user supplies; it never ships any. No game files, BIOS files, or artwork from any commercial game in the repo, the image, or the deliverable.
7. **No DRM circumvention.** No keys, no decryption of protected content, no bypassing of any protection. Emulators are legal; circumventing DRM is not. (This is why Yuzu died — encryption keys — not because emulation is illegal.)

### License rules

8. **The OS is a KNULLI fork; KNULLI is a Batocera fork; Batocera is GPL.** The OS must stay free and open: publish the source, keep GPL compliance, do not close-source any part of the OS. Selling the OS code as a closed product is impossible — buyers could legally redistribute it.
9. **Keep the OS and the games in separate repos with separate licenses.** OS = GPL (free). Games = Josh's original IP, proprietary, sold separately (see §5). Never mix GPL code into a game's code, and never put a game's assets into the OS repo.
10. **Third-party code:** check the license of anything reused (e.g., MustardTube's repo license before porting). Only use code whose license permits the use.

## 3. Fable orchestrator prompt

> You are the orchestrator for FlipOS, a bespoke KNULLI fork for the Anbernic RG SP (2026). Read the project brief and the legal guardrails in full before doing anything; the guardrails in §2 are binding on you and on every subagent you spawn.
>
> Your job is to plan and coordinate the build, not to write all the code yourself. Break the work into the workstreams in §4, spawn one subagent per workstream, and keep the overall architecture coherent. You are the only agent that talks across workstreams.
>
> Rules for you:
> - Start with the smallest provable thing: one custom app or one small cloned game that builds, runs on the Flip, and can be playtested. Do not attempt the full modernization before the pipeline is proven.
> - Keep the build on the KNULLI base (fork, do not rewrite). Preserve KNULLI's OTA update path and its PortMaster compatibility where possible.
> - Every subagent brief must include the legal guardrails (§2) verbatim or by reference to this file. Do not let a subagent start without them.
> - When a subagent's output is too close to an original game, reject it and send it back with instructions to make it more different. This is your job, not the playtester's.
> - Report cost as you go: input/output tokens per workstream, and flag any workstream whose debug loop is eating tokens faster than its estimate.
> - Josh is the playtester. Deliver each workstream as something he can flash and play, with a one-paragraph summary of what changed and what to test.
> - If any requirement in this file conflicts with what a subagent reports as technically impossible, bring the conflict to Josh with the options — do not silently drop a requirement.

## 4. Subagent briefs

### 4a. OS fork + customization

> Fork KNULLI Scarab for the RG SP (2026) and customize it into FlipOS. Requirements: boot cleanly on the Flip from TF1; keep KNULLI's OTA update path; modernize the theme/UI (requirements only — propose the look, do not assume one); add the lid "music mode" setting — a setting or button press that blocks lid-sleep so the Flip stays awake lid-closed with the screen off, while wake remains power-button-only. Keep the build reproducible from the repo. Legal guardrails (§2) apply: GPL compliance, publish source, no copyrighted ROMs or assets in the image.

### 4b. Game clone #1 — prove the pipeline

> Build ONE small original game **as a homebrew ROM** (e.g., .nes via cc65, or .md via SGDK) that proves the clone pipeline end to end. Era: Atari 2600 to Sega Genesis, 8/16-bit 2D only. Requirements: the game must be fully original — original art, music, name, levels, and characters — while playing like its genre (pick one genre: platformer, shoot-'em-up, or puzzle). **Art direction: pixel-art redos — keep the mechanics of the source genre/game, redraw the art as original pixel art; the fidelity of the art fits the age of the game** (chunky low-res pixels for a 2600-era game, richer 16-bit art for a Genesis-era one). **Consistent UI: all Dreadful games share the same loading, start, pause, and save screens** — one UI kit across the catalog, a deliberate plus over the hodgepodge of emulators and hardware. It must run in a standard emulator (Mesen, BlastEm, or RetroArch) AND on the Flip's KNULLI with no OS changes — the ROM format is the deliverable, not a native FlipOS app. Use only open toolchains (cc65, SGDK, GBDK); never use a console maker's SDK or leaked dev tools, and never include any BIOS or copyrighted code in the ROM. Legal guardrails (§2) apply in full: clone the genre, never the game; no original names, logos, sprites, music, or level layouts; do not copy the look and feel; when in doubt, make it more different. Deliver the ROM plus a short note stating which genre it draws on and what you changed to keep it original.

### 4c. Local multimedia

> Build or integrate a local-files media player for FlipOS: music, video, and audiobook playback from files on TF2. Requirements: play MP3/M4B/MP4/MKV from local storage; support lid-closed playback (works with the music-mode setting from workstream 4a); simple, thumb-friendly UI for a 720×480 screen. No streaming services in this workstream. Legal guardrails (§2) apply: no DRM circumvention, no copyrighted content shipped with the player.

### 4d. Stretch — Spotify (only after the core works)

> Add a Spotify player to FlipOS using librespot/spotifyd (Connect-speaker mode) or the Spotify Web API. Requirements: playback for a Premium account; lid-closed playback; no credentials stored in plaintext in the repo. Note: Spotify's Web API was restricted in Feb 2026 (no recommendations, search capped at 10 results, dev-mode apps limited to 5 accounts) — design around that. This is a stretch goal; do not start it until 4a–4c are done and playtested. Legal guardrails (§2) apply.

### 4e. Stretch — YouTube (only after the core works)

> Port or build a YouTube player for FlipOS on KNULLI. Reference: MustardTube (muOS app by PapaZolaRis, v0.9.11, public GitHub repo) proves YouTube playback on the SP; KNULLI ships MPV. Requirements: check the MustardTube repo license before reusing any of its code; the player swap is muOS Wasabi → KNULLI MPV, and packaging is .muxapp → PortMaster-style launch script. Non-DRM video only. This is a stretch goal; do not start it until 4a–4c are done and playtested. Legal guardrails (§2) apply.

## 5. Commercial model (context for the build, not a build task)

- **Positioning: "we aren't stealing your OS."** The preloaded-card market exists because people want a ready-to-play library — but it's built on stolen ROMs, which is exactly what got Anbernic flagged by the ESA. This is the clean version of that same convenience: a card that just works, with original games, nothing stolen.
- **Two purchase paths:** (1) buy the card — the bespoke FlipOS experience with all the games included; (2) buy the games individually as ROMs and download them to your hardware of choice.
- The OS is free (GPL). The sellable product is the clone games — original IP, sold as a pack on itch.io or via an in-OS store.
- A pre-flashed SD card (OS + games, ~$40–60) is a convenience product for non-technical buyers.
- Patreon/donations for the OS is hobby income.
- Realistic expectation: a few hundred to a few thousand dollars over a game pack's life — a viable side project, not a business, unless a clone breaks out.
- Keep OS and game code in separate repos (§2, rule 9) so the commercial split stays clean.

## 6. Cost discipline

- Fable 5.2: $8 per million input tokens, $40 per million output tokens. Fast mode doubles both. Opus 5.5 is half price ($4/$20) and Anthropic recommends it for most work.
- Unit anchor: 50K input + 10K output ≈ $0.80 on Fable 5.2. Output tokens cost 5× input; the debug loop eats input.
- Rough estimates: one custom app $15–40 in a tight loop, $50–150 if hardware fights back; a full modernization $200–1,000+.
- Sane shape: Fable as orchestrator, Opus for bulk code. Keep loops tight; report token spend per workstream.
- Fable is cloud-only and does not fit the fully-local AI goal — the local 120B lags on multi-step reasoning, which is why this build runs in the cloud.

## 7. What is NOT in this pack yet

- The actual build run (waits for the Dell, ETA Nov 23–30, 2026).
- Which genre/game is clone #1 (Josh picks, or Fable proposes three and Josh picks one).
- The FlipOS name/branding (do not name it after any existing game, company, or trademark).
- **OS name: "PixelOS" is ruled out** (Nov 18) — PixelOS is an active AOSP custom Android ROM (pixelos.org, Android 17), the same product category under the same name; PIXELOS is federally registered to TurboPlay Corp; Google owns PIXEL for phones/software. **Proposed name: DreadfulOS** (Nov 18) — sweep clean: no existing OS/product/company by that name, no federal mark, dreadfulos.com and dreadfulos.io available. It fits the studio brand (Pixel Dreadful makes DreadfulOS) and drops "Pixel," dodging the Google issue.
- **Build names: eldritch gods** (Nov 18) — Lovecraftian mythos names for DreadfulOS releases (Azathoth, Nyarlathotep, Yog-Sothoth, Shub-Niggurath, Cthulhu, Hastur, Dagon, Tsathoggua). Public domain names, widely used in games. Scheme TBD — Outer Gods for majors, Great Old Ones for minors is the natural split.
- **Studio name: Pixel Dreadful** (or The Pixel Dreadful) — Josh's call, Nov 18. No federal USPTO registration found for the name. Note: "Pixel Dread" is a live horror game (Android, pixeldread.com) one word apart in the same market; the differentiator is distinct branding — a distinct logo and visual identity, and the studio name used as a publisher mark, not a game title. Check pixeldreadful.com and social handles on a registrar before committing.
