# Cow Squad Galactic (CSG) — playtest notes + enemy-variant research

**For:** Claude (engineer) · **From:** Josh (decisions) + Ziggy (PM/design/research) · **Date:** 2026-12-23
**Note:** "CSG" is Josh's informal acronym for **Cow Squad Galactic** — working shorthand, not branding/final title (confirmed by Josh Dec 23, 2026). This note merges Josh's Dec 22 held note with his Dec 23 notes.

## Josh's notes (Dec 22 + Dec 23, 2026)

1. **Up the max speed of the ship.** Current top speed feels too slow.
2. **Remove the default all-screen destruction bombs.** No screen-wipe bomb as a starting/default weapon.
3. **Power-ups fall from the sky as pickups.** Player starts with none; pickups appear as levels progress and must be flown to / caught — movement and risk to collect, not a menu.
4. **Weapon classes pulled from classic shmups for now:**
   - Multi-beam (spread/multi-directional beam fire)
   - Homing missiles
   - BFG-style slow exploders (slow, huge, area-damage shots)
   - Four-way lasers
   - (Dec 22 examples also named twin blasters and auto blasters — same family; Claude proposes the starting set, Josh picks.)
5. **Main laser always reaches the end of the screen.** It doesn't have to reach further — but it must never fall short of the screen edge.
6. **Research enemy variants for higher levels** — done below; Claude proposes which to build, Josh picks.

## Enemy variants for higher levels (Ziggy research, Dec 23)

Genre archetypes, mechanics only — original names/art/expression. The principle: higher levels should add *new problems*, not just tougher versions of the same ship. Each variant below forces a different player behavior, and several interact with the new pickup weapons (that's the point — weapons and enemies should answer each other).

### Tier 1 — pressure variants (introduce one at a time)
- **Popcorn/zako swarms:** weak one-hit ships in dense formations (lines, Vs, sine-weave streams). Tests multi-beam/four-way coverage; punishes single-target builds. Formation shape is the design lever, not the individual ship.
- **Weavers:** sine-wave path ships, predictable over a full oscillation, slippery moment-to-moment. Tests tracking/lead aim; homing missiles answer them.
- **Chargers/kamikaze:** pause, telegraph, then dive at the player's position. Forces movement; counterplay is the sidestep after the telegraph. Must always be dodgeable or destructible before arrival.
- **Snipers:** hang at screen edge/top, fire single fast aimed shots with a visible charge-up. Forces the player out of a comfortable lane; main-laser reach matters here.

### Tier 2 — structure variants
- **Carriers:** large slow ships that continuously launch popcorn until destroyed. Creates a priority target and a milk-or-kill decision; BFG slow exploders answer them.
- **Shielded/armored ships:** frontal shield or armor that shrugs off the main laser; must be flanked, hit with exploders, or worn down. Makes weapon choice matter mid-level.
- **Splitters:** break into two/three smaller ships on death. Punishes point-blank kills; rewards keeping distance.
- **Minelayers:** drop drifting mines that persist as obstacles. Changes the safe geometry of the screen over time.
- **Turrets (ground/fixed):** stationary or slow-scrolling emplacements with aimed spreads. Lane-denial; four-way lasers and exploders answer them.

### Tier 3 — elite/boss variants
- **Mid-boss with destructible parts:** core plus turrets/missile pods that can be shot off individually, each part changing the pattern (the Battle Garegga school). Player chooses what to disable first.
- **Beam ship:** telegraphed sweeping beam that carves the screen into safe/unsafe zones. Positioning puzzle, not a DPS check.
- **Mirror/ace pilot:** a rival ship that dodges, repositions, and fires aimed bursts — a duel, not a pattern. Homing missiles vs. its dodges is the fun interaction.
- **Wall/fortress:** a screen-width structure with multiple turrets and a core; the level becomes breaching it section by section.

### Design rules to hold
- Introduce each variant alone first, then combine (weaver + sniper is a different problem than either).
- Every variant needs a readable silhouette at Flip size and a telegraph for its dangerous moment.
- Rank/difficulty should scale by *composition* (which variants, in what mix) before it scales by bullet speed/density.
- Pickup weapons should each be the best answer to something and a poor answer to something else; if one weapon answers everything, it's priced/dropped wrong.

## Open decisions for Josh (Claude proposes, Josh picks)

- Starting pickup set and drop rules (timed, enemy-dropped, or both); whether pickups stack/upgrade or replace.
- Which enemy variants to build first and at which levels they enter.
- Ship max-speed value (Josh playtests the feel).
