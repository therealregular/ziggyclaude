# Defender / Choplifter Extraction — First FlipOS Game Sketch

**Status:** Handed to Claude Dec 10, 2026 at the owner's request — requirements for the first FlipOS game build.
**Update:** Dec 10, 2026 (evening) — two-phase design added per the owner's voice notes; see Core loop step 4 and R11.
**Origin:** Josh's idea, Dec 10, 2026 — "Defender remake mixing Choplifter mechanics with an extraction shooter. How many humans can you save before the time limit?"
**Why this one first:** Small scope, original IP, built for the Flip's exact hardware. It is the prove-the-pipeline game from the FlipOS plan: if this ships and plays well on the device, the pipeline works.

## The game in one line

Fly rescue runs over hostile ground, pick up stranded humans one at a time, and get them to the extraction point before the clock runs out — every pickup is a risk-reward call against the timer.

## Core loop

1. **Scramble** — A run starts with a set number of humans scattered across the map and a countdown.
2. **Fly out** — Side-scrolling flight (Defender-style wrap or bounded map TBD in playtest) through enemy waves.
3. **Pick up** — Land or hover low to load a human, Choplifter-style. Carrying capacity is small (one or two at a time), so each pickup forces a choice: grab one more, or run for the extraction point now.
4. **Extract** — Fly survivors to the extraction point. On arrival the view zooms in on the ship and the extraction becomes its own defense phase: humans climb aboard while you defend them from a different firing position — Missile Command inverted, firing downward at threats rising toward the ship. Humans are banked only once the extraction completes; unbanked ones are lost if you die.
5. **End** — The run ends when the timer hits zero or the ship is destroyed. Score is humans saved.

## Requirements

- **R1 — One clear score.** Humans saved is the only score that matters. Display it big, always.
- **R2 — Every pickup is a decision.** Carrying capacity must be small enough that "one more" always costs time and risk. If the player can grab everyone in one trip, the game is broken.
- **R3 — The timer is the enemy, not just the waves.** Waves pressure the player; the clock ends the run. Both must be visible at all times.
- **R4 — Short sessions.** A run lasts roughly 3–5 minutes. Built for the Flip's pick-up-and-play use.
- **R5 — Death costs the unbanked.** Dying loses carried humans but keeps banked ones. The next run starts fresh.
- **R6 — D-pad and buttons only.** No analog sticks on the Flip. Flight, pickup, and firing must all work on D-pad + face buttons.
- **R7 — Readable on a 3.4" 480p screen.** Big sprites, high contrast, no tiny text during play. HUD is minimal: timer, humans saved, humans carried.
- **R8 — Lid-close pauses.** Closing the Flip pauses the run; opening resumes. The timer must not run while paused.
- **R9 — Original art, names, and music.** Mechanics are borrowed (Defender rescue + Choplifter pickup + extraction shooter); expression is all new. No copied sprites, names, or levels.
- **R10 — One difficulty curve, tuned by playtesting.** Josh is the playtester. Difficulty is set by feel on the device, not by formula.
- **R11 — Two phases, two feels.** The overworld is Defender-style side-scrolling combat; the extraction is a zoomed-in defense phase with a different firing position (downward, Missile Command inverted). The switch in camera and firing must read instantly — the player should feel the mode change.

## Deliberately out of scope (v1)

- No upgrades, unlocks, or meta-progression. The run is the game.
- No multiplayer or online anything.
- No story mode or cutscenes. A one-line premise on the title screen is enough.
- No enemies above 16-bit complexity — this is an 8/16-bit-era game by design.

## Open questions for Josh

1. **Carry capacity:** one human per trip (maximum tension) or two (slightly more forgiving)?
2. **Map:** Defender-style wrap-around, or a bounded map with a fixed extraction point?
3. **Enemies:** ground turrets + flying interceptors, or keep it to one enemy type for v1?
4. **Name:** needs an original title — not "Defender," not "Choplifter."
5. **Extraction phase:** does the zoom-in defense happen once per human delivered, or once per load when you arrive carrying humans? And how does downward firing map to D-pad + buttons?

## Suggested next step

Handed to Claude Dec 10, 2026: pick this up as the first FlipOS game build — one small game, requirements above, built for the Flip's hardware, playtested by Josh on the device. Open questions above are for Josh to answer.
