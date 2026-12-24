# Kawarimi — redesign brief

**For:** Claude (engineer) · **From:** Josh (decisions) + Ziggy (PM/design) · **Date:** 2026-12-23
**Status:** Josh's redesign direction, Dec 23, 2026. This brief supersedes the Dec 22 Kawarimi draft spec (`inbox/claude/2026-12-22-kawarimi-draft.md`) where they conflict.

## The strip-back

Josh's call: strip Kawarimi back to **more of a Pitfall clone**, reskinned as a **dungeon runner** (not a city). Mechanics first; art detail is wanted eventually but is explicitly *not* the priority now — get the timing and risk/reward right in grey-box, detail the art after the loop proves itself.

Mechanics inspiration only (Pitfall! and old-school brawlers): no names, art, layouts, or trade dress copied. Original Pixel Dreadful expression throughout.

## What stays from the Dec 22 concept

- Premise: a ninja who stole something valuable from a rival clan and is escaping with it.
- The rival clan is always catching up. Waiting or dawdling is punished.
- Being caught turns the game into a fight; fighting free restarts the chase.
- Log-substitution extraction: the player can extract (turn into a log, vanish) to end the run and bank the score.
- Score is survival/distance-based (exact formula Claude proposes, Josh picks).

## What changes

### Setting: dungeon, not city/rooftops
- Underground dungeon/tomb/temple complex: stone corridors, pits, traps, treasure. Screens or screen-stretches in the Pitfall manner — discrete, readable hazard rooms the player learns to read at a glance.
- The stolen treasure is the fiction for why the clan pursues and why extraction banks value.

### Core loop: timed-jump hazards
- The moment-to-moment game is **Pitfall-style hazards that demand timed jumps** and precise movement: swinging blades/pendulums, rolling boulders, pit traps, spike floors, collapsing bridges, dart traps, timed doors, crumbling ledges, water/lava pits with moving platforms — Claude proposes the hazard set, Josh picks.
- Hazards are *timing* problems, not combat problems. No fighting in the runner sections at all.
- Optional risk detours: treasure pickups placed on the dangerous line (over the pit, past the blade's arc, down the side shaft) so greed costs time and safety.

### Fighting: only when caught
- Combat happens **only when the clan catches up**, and then it becomes an **old-school brawler** segment: simple, readable, a few clan fighters, fight to escape.
- Winning the brawl restarts the chase loop (pursuit pressure resets, possibly a notch harder each time — Claude proposes escalation, Josh picks).
- Losing the brawl ends the run (or costs the treasure — Claude proposes, Josh picks).

### The whole point: risk vs. reward on time
- The core tension is **how long the player takes to get past each level/stretch vs. the clan catching up**. Every hazard is a time decision: rush the timed jump and risk the pit, or wait for the safe window and hear the clan getting closer.
- Pursuit pressure must be *legible*: the player should always be able to feel how close the clan is (audio/visual cue — Claude proposes) without a HUD number doing all the work.
- Treasure detours, safe-but-slow routes, and extraction timing all feed the same dial: greed and caution both cost time; time is what the clan eats.
- Extraction (log substitution) is the pressure valve: bank now, or push one more stretch for more treasure/score with the clan closer than ever.

## Art direction (later, not now)

- More detail in the art is wanted — dungeon stonework, torchlight, carved detail — but **mechanics first**. Grey-box/placeholder art is correct for the next build; do not spend the pass on art detail until Josh approves the loop.
- Flip-first: readable at 720×480, D-pad + buttons, short sessions, Pixel Dreadful Newsstand Badge boot splash.

## First milestone (grey-box)

1. A run of connected dungeon screens/stretches with at least 4–5 distinct timed-jump hazards.
2. Pursuit pressure with a legible proximity cue; dawdling visibly/audibly brings the clan closer.
3. Caught → old-school brawler segment → escape restarts the chase, harder.
4. Treasure pickups on risky lines; log-substitution extraction banks the run.
5. Score readout that makes the time/risk tradeoff visible at run end.

Success test: Josh catches himself rushing a jump he should have waited on because he could *feel* the clan behind him — and greedily detouring for treasure anyway.

## Open decisions for Josh (Claude proposes, Josh picks)

- Hazard set and screen structure (discrete screens vs. continuous scroll).
- Pursuit model: literal timer, distance that shrinks, clan members appearing at screen edge, etc.
- Brawler format: single-screen arena vs. short scrolling segment; moveset size.
- Lose condition: death, capture, or treasure loss; extraction scoring formula.
- Escalation between chase loops.
